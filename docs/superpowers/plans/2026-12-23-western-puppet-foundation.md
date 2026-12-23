# Western Puppet Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task by task. Steps are numbered.

**Goal:** Install a My Cloud package on an EX2 Ultra that serves an HTTPS health page on `cloud.local`, then run the proofs that decide how the features get built.

**Architecture:** One static Go binary runs in a Debian 13 container under the community Docker app. A My Cloud `.bin` package installs, starts and stops the container. Certificates and state live in a data folder that survives upgrades.

**Tech Stack:** Go (standard library only in this plan), Docker Compose, POSIX `sh` for package scripts, `mksapkg-OS5`.

**Spec:** `docs/design.md`

## Plan Series

The design covers several independent subsystems, so each gets its own plan.

| Order | Plan | Starts When |
| --- | --- | --- |
| 1 | Foundation and proofs (this plan) | Now |
| 2 | Sign-in and roles | The `cloud.local` passkey and share password proofs have results |
| 3 | Recipe library | Plan 2 is done |
| 4 | Hosts and runs | The 1Password and push proofs have results |
| 5 | PXE net-boot | The proxy PXE proof has a result and pxeboot has proxy DHCP |

## Global Constraints

| Constraint | Value |
| --- | --- |
| Target | `MyCloudEX2Ultra`, `linux/arm/v7`, 1 GB RAM |
| Build | `CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7` |
| Container base | `debian:trixie-slim` |
| Docker | [polius/wd-mycloud-docker](https://github.com/polius/wd-mycloud-docker) must be installed first |
| PXE app | [pxeboot](https://github.com/chances/wd-mycloud-pxe) must be installed first. It owns the boot ports. |
| Host name | `cloud.local` |
| Ports | `8443` for HTTPS, `8480` for the CA certificate only. These two numbers are set by this plan. |
| Secrets | Never over plain HTTP. Private keys have mode `0600`. |
| Package format | [WD-NAS-App-Builder guides](https://github.com/paul-norman/WD-NAS-App-Builder/tree/main/guides) |
| Writing | No em dashes in any generated file |
| Git | Commit on `main`. Subjects are imperative and capitalized, with no prefix, like `Add a health endpoint`. |

## Review Focus

| Condition | Expected Behavior | Pinned In |
| --- | --- | --- |
| The package is upgraded or reinstalled | The same CA stays, so devices keep trusting the NAS | Tasks 2 and 4 |
| The NAS clock is behind when certificates are made | Certificates are already valid | Task 2 |
| The NAS reboots | The app comes back without any action | Task 4 |
| The community Docker app is missing | Start fails with a message that names it | Task 4 |
| A request asks port 8480 for anything but the CA certificate | It gets 404 | Task 3 |

---

### Task 1: Health Endpoint

**Files:** create `go.mod` (module `github.com/snow-developments/western-puppet`), `internal/server/server.go`, test `internal/server/server_test.go`.

**Interfaces:** produces `server.Info{Version string}` and `server.New(info Info) http.Handler`.

1. Write the failing test.

```go
package server

import (
	"net/http"
	"net/http/httptest"
	"testing"
)

func TestHealthz(t *testing.T) {
	rec := httptest.NewRecorder()
	New(Info{Version: "0.1.0"}).ServeHTTP(rec, httptest.NewRequest(http.MethodGet, "/healthz", nil))
	if rec.Code != 200 || rec.Body.String() != `{"status":"ok","version":"0.1.0"}`+"\n" {
		t.Fatalf("got %d %q", rec.Code, rec.Body.String())
	}
}
```

2. Run `go test ./internal/server/` and expect a failure naming `New` as undefined.
3. Implement `New` with `http.ServeMux` and `encoding/json`.
4. Run `go test ./internal/server/` and expect `ok`.
5. Commit with the message `Add a health endpoint`.

### Task 2: Private Certificate Authority

**Files:** create `internal/certs/certs.go`, test `internal/certs/certs_test.go`.

**Interfaces:** produces `certs.EnsureCA(dir string, now time.Time) (*CA, error)` with field `CA.Cert *x509.Certificate` and file `dir/ca.crt`, and `(*CA) IssueServer(dir, host string, now time.Time) (certPath, keyPath string, err error)`.

1. Write the failing tests.

```go
package certs

import (
	"crypto/tls"
	"crypto/x509"
	"os"
	"path/filepath"
	"testing"
	"time"
)

var now = time.Date(2026, 12, 23, 12, 0, 0, 0, time.UTC)

func TestCAIsKeptAcrossRuns(t *testing.T) {
	dir := t.TempDir()
	a, err := EnsureCA(dir, now)
	if err != nil {
		t.Fatal(err)
	}
	b, err := EnsureCA(dir, now.Add(24*time.Hour))
	if err != nil || !a.Cert.Equal(b.Cert) {
		t.Fatalf("CA changed: %v", err)
	}
	info, err := os.Stat(filepath.Join(dir, "ca.key"))
	if err != nil || info.Mode().Perm() != 0o600 {
		t.Fatalf("ca.key mode: %v", err)
	}
}

func TestServerCertVerifiesEvenWithASlowClock(t *testing.T) {
	dir := t.TempDir()
	ca, err := EnsureCA(dir, now)
	if err != nil {
		t.Fatal(err)
	}
	certPath, keyPath, err := ca.IssueServer(dir, "cloud.local", now)
	if err != nil {
		t.Fatal(err)
	}
	pair, err := tls.LoadX509KeyPair(certPath, keyPath)
	if err != nil {
		t.Fatal(err)
	}
	leaf, err := x509.ParseCertificate(pair.Certificate[0])
	if err != nil {
		t.Fatal(err)
	}
	roots := x509.NewCertPool()
	roots.AddCert(ca.Cert)
	_, err = leaf.Verify(x509.VerifyOptions{DNSName: "cloud.local", Roots: roots, CurrentTime: now.Add(-23 * time.Hour)})
	if err != nil {
		t.Fatal(err)
	}
}
```

2. Run `go test ./internal/certs/` and expect a build failure naming `EnsureCA`.
3. Implement with ECDSA P-256. Set `NotBefore` to `now` minus 24 hours, the CA lifetime to 10 years and the server lifetime to 397 days. Never overwrite an existing `ca.key`. Return an error when `ca.key` exists and `ca.crt` does not.
4. Run `go test ./internal/certs/` and expect `ok`.
5. Commit with the message `Add a private certificate authority`.

### Task 3: Program Entry Point

**Files:** create `cmd/western-puppet/main.go`, modify `internal/server/server.go`, test `internal/server/server_test.go`.

**Interfaces:** consumes Tasks 1 and 2. Produces `server.NewCAOnly(caPath string) http.Handler` and the flags `-data /data`, `-host cloud.local`, `-https :8443`, `-http :8480`.

1. Add the failing test to `server_test.go`, with `os` and `path/filepath` imported.

```go
func TestCAOnlyHandler(t *testing.T) {
	ca := filepath.Join(t.TempDir(), "ca.crt")
	if err := os.WriteFile(ca, []byte("CERT"), 0o644); err != nil {
		t.Fatal(err)
	}
	for path, want := range map[string]int{"/ca.crt": 200, "/healthz": 404, "/ca.key": 404, "/": 404} {
		rec := httptest.NewRecorder()
		NewCAOnly(ca).ServeHTTP(rec, httptest.NewRequest(http.MethodGet, path, nil))
		if rec.Code != want {
			t.Errorf("%s: got %d want %d", path, rec.Code, want)
		}
	}
}
```

2. Run `go test ./internal/server/` and expect a failure naming `NewCAOnly`.
3. Implement `NewCAOnly`, serving only `GET /ca.crt` with the type `application/x-x509-ca-cert`.
4. Implement `main`: ensure the CA in `-data`, issue a server certificate at each start, then serve both listeners. Exit with the listener's error if a port is taken.
5. Run `go test ./...` and expect `ok`.
6. Run `CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -o dist/western-puppet ./cmd/western-puppet`, then `file dist/western-puppet`. Expect `ELF 32-bit LSB executable, ARM` and `statically linked`.
7. Commit with the message `Serve HTTPS and the CA certificate`.

### Task 4: Container and My Cloud Package

**Files:** create `deploy/Dockerfile`, `deploy/compose.yaml`, `package/apkg.rc`, `package/{preinst,install,init,start,stop,clean,remove}.sh`, `scripts/build-package.sh`, test `test/package_test.sh`.

**Interfaces:** consumes `dist/western-puppet`. Produces `dist/*.bin` for `MyCloudEX2Ultra`.

| Value | Setting |
| --- | --- |
| `apkg.rc` | `Package: western-puppet`, `Version: 0.1.0`, `AddonShowName: Western Puppet`, `CenterType: 1`, `UserControl: 1`, `InstDepend: pxeboot`, `StartDepend: pxeboot` |
| Compose service | `network_mode: host`, `restart: unless-stopped`, volume `${WP_DATA}:/data` |
| Data folder | `/mnt/HD/HD_a2/Nas_Prog/western-puppet_data`, outside the install folder |
| Missing Docker message | `Western Puppet needs the Docker app (polius/wd-mycloud-docker).` |

1. Write `test/package_test.sh`. It runs `start.sh` with an empty `PATH` directory and expects a non-zero exit and the message above on stderr. It then creates a fake data folder holding `ca.key`, runs `remove.sh`, and expects `ca.key` to still exist. Both scripts take the data folder from `WP_DATA`, which defaults to the path in the table.
2. Run `sh test/package_test.sh` and expect a failure because the scripts are missing.
3. Write the Dockerfile, compose file, package files and scripts. `start.sh` runs `docker compose up -d` and `stop.sh` runs `docker compose stop`.
4. Write `scripts/build-package.sh` to build the ARM binary, save the image with `docker save`, and run `mksapkg-OS5 -E -s -m MyCloudEX2Ultra`. The tool is an x86-64 binary from the builder repository, and the script takes its path from `MKSAPKG`.
5. Run `sh test/package_test.sh` and expect exit status 0.
6. Run `MKSAPKG=<path> sh scripts/build-package.sh` and expect one `.bin` file in `dist/`.
7. Commit with the message `Package the app for My Cloud OS 5`.

### Task 5: Install and Verify on the NAS

**Files:** create `docs/proofs.md` with the columns Proof, Date, Result and Evidence.

This task needs the NAS. The person installs the package, or connects the computer that can reach the NAS to the session.

1. Install the Docker app, pxeboot, then the `.bin`, through **Apps > Install an app manually**.
2. From a LAN computer, run `curl -o ca.crt http://cloud.local:8480/ca.crt`.
3. Run `curl --cacert ca.crt https://cloud.local:8443/healthz`. Expect `{"status":"ok","version":"0.1.0"}`.
4. Reboot the NAS and repeat step 3. Expect the same output.
5. Reinstall the `.bin`, download `ca.crt` again and compare it with the first copy. Expect identical files.
6. Record the Docker proof in `docs/proofs.md`, then commit with the message `Record the foundation proofs`.

### Task 6: Run the Feature Proofs

**Files:** modify `docs/proofs.md`, create `scripts/proofs/` as each proof needs it.

Each proof is throwaway work. Only its result is kept. A failed proof goes back to the design before its plan starts.

| Proof | Method | Passes When |
| --- | --- | --- |
| `cloud.local` passkeys | A one-page WebAuthn register and sign-in served with the private CA | Works from Windows, macOS, Linux and Android |
| NAS share password check | From the container, check one share user's password against the NAS file service | A right password passes, a wrong one fails, and nothing stores it |
| Proxy PXE | pxeboot's `dnsmasq` with `dhcp-range=<subnet>,proxy` added, and an iPXE loader in `/shares/boot`. Check that the system `dnsmasq` does not conflict. | A UEFI machine on the eero network reaches the iPXE prompt |
| Server memory | OpenVox Server in a container with one worker and a 512 MB heap | A class set compiles while a large file copy keeps running |
| 1Password references | `op read` in a class under `puppet apply` and under an OpenBolt push | The value resolves on the host and never appears on the NAS |
| 1Password on Android | `op read` on the rooted phone | One secret is read |
| Android host | `puppet apply` of a one-file class on the rooted phone | The file appears |

1. Run one proof at a time, in the table's order.
2. Record each result with its command output in `docs/proofs.md`.
3. Commit after each proof with the message `Record the <proof name> proof`.
