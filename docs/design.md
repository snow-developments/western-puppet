# Western Puppet Design

Western Puppet is a My Cloud app that orchestrates and serves shared Puppet classes to hosts on the home LAN. The screen mockups are on the [design canvas](https://claude.ai/artifact/DH6EaXPe3Jw27AqzRgim3a).

## Goals and Scope

| Topic | Decision |
| --- | --- |
| Intent | Orchestrate and serve shared Puppet classes to LAN hosts from the My Cloud NAS. |
| First version | Hosts and runs, recipe library, PXE net-boot. |
| Delivery methods | Scheduled pull with `puppet apply`, push runs with OpenBolt, and server mode behind a memory test. |
| Hosts | Debian, Arch Linux, rooted Android, Windows, macOS. |
| First target | MyCloudEX2Ultra (armhf). |
| Future work | Other NAS architectures, and direct NAS management including storage shares. |
| Failure conditions | The NAS stops serving files because the app used its memory, or the LAN loses addresses because the NAS is off. |

## Architecture

| Part | Runs In | Job |
| --- | --- | --- |
| My Cloud package (`.bin`) | NAS dashboard | Installs, starts and stops the containers. Shows the app panel. |
| Web app | Debian 13 container | The app screens, on their own port with their own sign-in. |
| Recipe repository | NAS share | Bare git repository and single source of truth. |
| OpenBolt | Debian 13 container | Push runs over SSH and WinRM. |
| [pxeboot](https://github.com/chances/wd-mycloud-pxe) | Separate My Cloud app | TFTP from `/shares/boot`, plus proxy DHCP, which it does not have yet. |
| Boot HTTP server | Debian 13 container | HTTP boot menu and OS images. |
| OpenVox Server | Optional container | Agent pull with certificates, once the memory test passes. |

| Stack Choice | Decision |
| --- | --- |
| Language | Go, built as one static ARM binary. [Deno has no 32-bit ARM build](https://github.com/denoland/docs/blob/main/runtime/getting_started/installation.md). |
| Passkeys | [go-webauthn](https://github.com/go-webauthn/webauthn) |
| Icons | [Lucide](https://lucide.dev) |

## Dependencies

| App | Western Puppet Needs It For | Change Needed |
| --- | --- | --- |
| [polius/wd-mycloud-docker](https://github.com/polius/wd-mycloud-docker) | Running the containers | None |
| [pxeboot](https://github.com/chances/wd-mycloud-pxe) | Net-boot: TFTP and proxy DHCP | Add proxy DHCP. It serves TFTP only and leaves DHCP to the router. |

Western Puppet writes boot loaders into `/shares/boot`, which pxeboot serves. Only pxeboot listens on the boot ports.

## Approaches

| Approach | Trade-Off | Result |
| --- | --- | --- |
| Share first, server switch | No catalog server or agent certificates on day one. | Chosen |
| Full server on the NAS | Every feature, on 1 GB of RAM. | Not chosen |
| Server on another host | Needs a second always-on machine. | Not chosen |

## Screens

| Screen | Contents |
| --- | --- |
| Dashboard app panel | Launch button and the one-time code for the first admin. The code section disappears once an admin exists. |
| Sign In | Passkey button, an "Or" divider, username with passkey autofill, and authenticator code. |
| Hosts and Runs | Host table, push run, last failure, server status and Add Host. |
| Recipe Library | Class list, editor, commit form, remote development address and GitHub mirror. |
| PXE Net-Boot | Boot loaders, boot steps and the USB image fallback. |

## Behavior

| Area | Behavior |
| --- | --- |
| Terms | A group of Puppet resources is a class. |
| Editor | Syntax highlighting. File changes are saved automatically. Puppet validation runs 0.25 seconds after typing stops. |
| Autosave status | "Saved just now", then "Saved less than a minute ago" after 30 seconds, then "Saved N minutes ago". A lost connection shows "Connecting...". An unrecoverable failure shows "Error" and disables the editor. |
| Commit | Disabled while the file is unchanged. It opens a form for the commit message and description. |
| Apply a run | Every Apply Run shows a confirmation dialog. |
| GitHub mirror | Pulled hourly. A diverged branch is flagged and never overwritten. |
| Unsaved work | Kept in the browser and sent again after the next sign-in. |
| Copy buttons | "Copied!" shows for 3 seconds, only when the clipboard write succeeds. |

## Interface Conventions

| Element | Convention |
| --- | --- |
| Layout | Dense monochrome console with WD blue (`#00679F`) as the primary color. Desktop first. |
| Tables | Lines only between rows, zebra row backgrounds and a highlight on hover. |
| Cards | Actions and their captions sit at the bottom of the card. |
| Headings | Each card heading has a monochrome prefix icon. |
| Instructions | Ordered lists, never tables. |
| Dialogs | Add and create forms, and run confirmations, open as modal dialogs over a shaded backdrop. |
| Components | Elements used more than once are shared components on the canvas's Design System page. |
| Builder notes | Implementation notes are sticky notes on the canvas, never screen text. |

## Roles

| Role | Access |
| --- | --- |
| Admin | Everything. |
| Viewer | Sees hosts, runs and boot entries. Has no Recipe Library, class link, host checkboxes or Push Run card. Cannot run the memory test or change server status, add hosts or add boot entries. Can download the USB image. |

## Sign-In and Security

| Topic | Decision |
| --- | --- |
| Sign-in | Passkey, or username and a rolling authenticator code. Either one is enough. There are no app passwords. |
| Usernames | The same as the NAS share users. |
| Session | Server session cookie, following [RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.html) for single-domain apps. |
| Expiry | A warning toast appears 2 minutes before 30 idle minutes, with "Stay Signed In" and "Sign Out". Expiry returns to sign-in. A session ends after 12 hours. |
| Session controls | Sign out everywhere. |
| Asks again | Apply Run and sign-in setting changes. |
| Code guessing | Each wrong code waits longer, and five tries lock sign-in. A code works only once ([RFC 6238](https://www.rfc-editor.org/rfc/rfc6238.html)). |
| HTTPS | A private CA installed on each device. The NAS answers to `cloud.local`. |
| Recovery | SSH reset command, or reinstall. |
| Reach | Home LAN only. |
| Audit log | Sign-ins, failed sign-ins, push runs, commits and boot changes. |
| API access | None for scripts or command lines. |

The references are the OWASP [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) and [Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) cheat sheets.

## Sign-In Flows

### First Admin

1. The dashboard app panel shows a one-time code.
2. The admin runs the wizard from the public share and enters the code.
3. The wizard installs the private CA and opens the app to enroll.

### New User

1. The user runs the wizard from the public share.
2. The user proves their name with their NAS share password over HTTPS. The app does not store it.
3. The user picks a passkey or a rolling code.
4. For a code, the wizard shows a QR code to save in an authenticator app.

Any NAS share user can enroll this way, and joins as a viewer. There are no invite links.

### Passkey Sign-In

1. Pick the passkey offered in the username field, or press the passkey button.
2. The server starts a session.

### Code Sign-In

1. Enter the username and the current code.
2. The server starts a session.

## Keys and Secrets

The server never reads class secrets. The NAS uses its own keys.

| Secret | Kept In | How It Is Used |
| --- | --- | --- |
| Wi-Fi passwords, API tokens, user SSH keys | 1Password | A class holds an [`op://` reference](https://www.1password.dev/cli/secret-references). The host reads the value with its own 1Password client. |
| Host 1Password sign-in | Each host | Desktop app integration on desktops. A [service account](https://www.1password.dev/service-accounts) token sent over SSH after approval on headless hosts. |
| Pull private key | That host | One read-only key per host, made on the host. Only the public half is sent. |
| Push private keys | Protected files on the NAS | One SSH key pair per host. The host gets the public half. |
| CA key and authenticator seeds | Protected files on the NAS | Never sent to hosts. |

Puppet installs the 1Password desktop apps, browser extensions and CLI on hosts. Secrets never cross plain HTTP.

## Host Enrollment

### Existing Machine

1. Mount the public share.
2. Run the wizard script, which installs and sets up the Puppet client.
3. Enter the device code the wizard shows into Add Host ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628.html)).
4. Approve the host.
5. Run a manual pull.

### Net-Boot Install

1. The stock iPXE loader fetches the boot files. Any LAN device can fetch them, and no secret travels.
2. The installer makes a key pair on the host and sends the public key.
3. The admin compares the fingerprint and approves the host.
4. The host pulls its class with its own read-only key.

Stock iPXE cannot trust a private CA without a [custom build](https://ipxe.org/crypto), so net-boot uses no token.

## Constraints

| Constraint | Source |
| --- | --- |
| Community Docker is tested on the EX2 Ultra. The package depends on it. | [polius/wd-mycloud-docker](https://github.com/polius/wd-mycloud-docker) |
| OpenVox 9 has armhf agent and OpenBolt builds for Debian 13. Server packages need Java 21 or 25. | [OpenVox platforms](https://docs.openvoxproject.org/openvox/latest/supported_platforms.html) |
| The server guide sizes the heap at 512 MB plus 512 MB per worker. | [Tuning guide](https://docs.openvoxproject.org/openvox-server/latest/tuning_guide.html) |
| Arch Linux has a community agent package. No official Android package is listed, so Android support is unverified. | [AUR package](https://aur.archlinux.org/packages/openvox-agent-bin) |
| The eero router turns off DHCP only in bridge mode, so the eero keeps DHCP and pxeboot proxies PXE. | [eero support](https://eero.com/support/articles/what-features-do-i-lose-if-i-put-my-eeros-in-bridge-mode) |
| Passkeys do not work on an IP address. | [RP ID rules](https://web.dev/articles/webauthn-rp-id) |
| WD guarantees OS 5 support through 2026. | [WD notice](https://www.westerndigital.com/en-ca/support/software/my-cloud-os/os3/os3-eos) |
| A community builder documents the app package format and build tool. | [WD-NAS-App-Builder](https://github.com/paul-norman/WD-NAS-App-Builder) |

## Proofs to Run Before Building Features

| Proof | Passes When |
| --- | --- |
| Docker and Debian 13 on the NAS | A container runs and survives a reboot. |
| Server memory | OpenVox Server compiles a real class set while file transfers stay usable. |
| Proxy PXE | A UEFI machine on the eero network reaches the boot menu. |
| Android host | A rooted phone applies a class. |
| Passkeys on the LAN | A passkey registers and signs in on `cloud.local` with the private CA, from Windows, macOS, Linux and Android. |
| 1Password references | A reference resolves on the host under `puppet apply` and under an OpenBolt push. |
| 1Password on Android | A rooted phone reads one secret. The CLI install guide lists no Android build. |
| NAS share password check | The app verifies a share user without storing the password. |

## Future Work

An Account and Security page lets users add and enroll a passkey in their authenticator account. The reset command link copies the one-line reset command.
