# Caramo Print Agent

A small background program installed on each restaurant workstation. It lets
the Caramo POS application print silently on the thermal printers the restaurant
actually owns — whatever the brand, whatever the operating system.

**The agent never interprets ESC/POS and never decides what to print.** The
platform renders the receipt into an exact byte payload; the agent delivers
those bytes to a printer and reports what happened.

---

## Why an agent exists

A browser cannot open a TCP socket, claim a USB endpoint, or send a paper-cut
pulse. Every reliable design therefore routes the job through something:

| Transport | Install | Brands | Browser | Role |
|---|---|---|---|---|
| **`agent`** | one small app per station | **all** | **all** | **Primary** |
| `webusb` | none (Chromium only) | needs driver work on Windows | Chromium | Zero-install path |
| `webserial` | none (Chromium only) | USB-serial adapters | Chromium | Zero-install path |
| `browser-print` | none | all | all | Degraded fallback |
| `server` | none | internet-reachable printers only | n/a | Edge case |

Brand-independence comes from two facts: **ESC/POS is the industry standard**,
and delivery goes through the **OS print queue** or **TCP 9100** — never
through per-brand code. A BIXOLON SRP-350, an Epson TM-T88VI, an Xprinter
XP-Q200 and an OSCAR POS88C all work with the same agent.

---

## What it does

- **Discovers** printers: OS print queues (Windows spooler, CUPS), network
  printers announcing themselves over mDNS/Bonjour, and a bounded local-subnet
  sweep for port 9100.
- **Delivers** raw bytes: the Windows spooler in `RAW` mode (so the merchant's
  existing driver keeps working), CUPS `lp -o raw` on macOS and Linux, or a
  raw TCP socket to a network printer.
- **Queues** jobs per printer, serialised, with retry and backoff, and an
  ordered failover list for a backup printer.
- **Reports** status: job queued, printing, printed, failed, paper out,
  printer offline.
- **Serves** a secure local API for the POS application.

---

## Security

The agent is a privileged local process. It is built accordingly.

| Control | Detail |
|---|---|
| Binding | `127.0.0.1` only. LAN mode is opt-in and requires device pairing. |
| Origin allow-list | Only the configured POS origin may call it. |
| DNS-rebinding guard | Requests with a non-loopback `Host` header are rejected. |
| Chrome PNA | The Private Network Access preflight and permission prompt are handled. |
| **Never accepts bytes from a page** | The agent fetches the payload from the platform using a signed, single-use job token. A hostile web page cannot make the printer emit arbitrary content. |
| Credential | A revocable, branch-scoped station token, issued through a pairing code entered in Panel. |
| Updates | Signature-verified, not merely checksum-verified. |
| Privilege | Runs as a user process. No elevated rights. No raw USB access needed on Windows. |

---

## Protocol

The agent speaks the **`qz-tray.js`-compatible** WebSocket protocol
(`qz.connect()` / `qz.print()` / `qz.disconnect()`). This is deliberate: if a
client ever prefers the commercial QZ Tray agent, the POS application code
does not change — one `PrinterTransport` interface, two drivers.

The protocol types are published as `@caramo-technologies/print-client` from
[`Caramo-Technologies/platform`](../platform).

---

## Technology

| Concern | Choice |
|---|---|
| Language | **Go** |
| Rationale | A single static binary per OS/architecture, all targets cross-compiled from one Linux CI runner, instant startup, no runtime to install |
| Windows delivery | `win32print` — `OpenPrinter` → `StartDocPrinter` with the `RAW` datatype → `WritePrinter` |
| macOS / Linux delivery | `lp -d <queue> -o raw` via CUPS |
| Network delivery | Raw TCP to port 9100 |
| Release | GitHub Releases, signature-verified manifest, background self-update |

---

## Releases

| Platform | Artifact |
|---|---|
| Windows 10/11 | `caramo-agent-<version>-windows-amd64-setup.exe` and a portable `.zip` |
| macOS 12+ | `caramo-agent-<version>-macos-universal2.pkg` (signed, notarised, stapled) and a `.zip` |
| Debian/Ubuntu | `...-linux-amd64.deb`, `...-linux-arm64.deb`, `...-linux-amd64.tar.gz`, `...-linux-arm64.AppImage` |

> **Code signing** is a recurring cost, not a technical obstacle: an Apple
> Developer ID ($99/yr) and a Windows Authenticode certificate
> (roughly $150–400/yr) remove the Gatekeeper and SmartScreen warnings. Until
> then, the setup instructions explain how to allow the application.

---

## Documentation

| Document | Purpose |
|---|---|
| [`agreed-design/MASTER_ARCHITECTURE.md`](../agreed-design/MASTER_ARCHITECTURE.md) §7 | The print architecture end to end |
| [`agreed-design/decisions/ADR-0005-printing-architecture.md`](../agreed-design/decisions/ADR-0005-printing-architecture.md) | Why the platform renders and the transport only delivers |
| [`agreed-design/decisions/ADR-0008-print-agent-technology.md`](../agreed-design/decisions/ADR-0008-print-agent-technology.md) | Why Go, why qz-compatible, how it is distributed |
| [`agreed-design/POS/ARCHITECTURE.md`](../agreed-design/POS/ARCHITECTURE.md) | How POS integrates with the agent |
| [`agreed-design/POS/SPECIFICATION.md`](../agreed-design/POS/SPECIFICATION.md) §4.4 | The physical acceptance plan for the OSCAR POS88C |

---

## Local development

```bash
go build ./cmd/caramo-agent
go test ./...
```

## Commands

| Command | Purpose |
|---|---|
| `go build ./cmd/caramo-agent` | Build for the host |
| `go test ./...` | Run the tests |
| `go run ./cmd/caramo-agent --discover` | List the printers this machine can reach |
| `go run ./cmd/caramo-agent --test-receipt` | Print a conformance receipt |
| `GOOS=windows GOARCH=amd64 go build ./cmd/caramo-agent` | Cross-compile |

---

## Status

Design complete and approved. **No implementation code exists yet.** The
current phase is **Phase 5 — POS: order taking and operations** (tasks `O-507`
and `O-508`).

---

## Licence

Proprietary — Caramo Technologies. All rights reserved.
