# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`AGENTS.md` is the real file and `CLAUDE.md` is a symlink to it.

## Current State

The repository holds only a design and a plan. There is no Go code, `go.mod`, build script or linter configuration yet.

`docs/design.md` is the spec and `docs/superpowers/plans/` holds the implementation plans. Read both before changing anything. The design is split into several plans, and the plan series table says what each later plan waits for.

The screen mockups live outside the repository, on the [design canvas](https://claude.ai/artifact/DH6EaXPe3Jw27AqzRgim3a). Its Design System page holds the shared components.

## Commands

These come from the foundation plan and work only after its tasks create the code.

Run all tests:

```sh
go test ./...
```

Run one test:

```sh
go test ./internal/server/ -run TestHealthz
```

Build for the NAS:

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -o dist/western-puppet ./cmd/western-puppet
```

Test the package scripts:

```sh
sh test/package_test.sh
```

Build the `.bin` package, with `MKSAPKG` set to the path of `mksapkg-OS5`:

```sh
MKSAPKG=<path> sh scripts/build-package.sh
```

## Architecture

Western Puppet is a WD My Cloud OS 5 app that serves shared Puppet classes to LAN hosts. The first target is a 32-bit ARM NAS with 1 GB of RAM, and that limit drives most choices.

| Layer | How It Fits |
| --- | --- |
| Package | A My Cloud `.bin` installs, starts and stops the containers. |
| Runtime | One static Go binary in a Debian 13 container, under the community Docker app. |
| State | A bare git repository on a NAS share is the single source of truth for classes. Certificates and state sit in a data folder that survives upgrades. |
| Delivery | Hosts pull and run `puppet apply`, or the NAS pushes with OpenBolt. OpenVox Server stays off until a memory test passes. |
| Net-boot | The separate [pxeboot](https://github.com/chances/wd-mycloud-pxe) app owns the boot ports, TFTP and proxy DHCP. Western Puppet adds the HTTP boot menu and images. pxeboot does not yet have proxy DHCP. |
| Secrets | Classes hold 1Password references that hosts resolve themselves. The server never reads class secrets. |

The LAN router keeps DHCP, so net-boot must not hand out addresses.

## Rules

Commit on `main`. Subjects are imperative and capitalized, with no prefix or trailing period, such as `Add a health endpoint`. Bodies are lists that start with verbs.

Generated files contain no em dashes.

Secrets never cross plain HTTP, and private keys have mode `0600`.

A group of Puppet resources is called a class.

Follow the Interface Conventions table in `docs/design.md` for any screen or mockup change.

Features that depend on an unproven assumption wait for its proof. The proofs are listed at the end of `docs/design.md`.
