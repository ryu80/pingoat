# Pingoat

**Watch many network destinations at once — and see exactly when, and how, something went wrong.**

Pingoat is a free network monitor for Windows that needs no installation. It checks many hosts and services side by side (Ping, TCP ports, HTTP/HTTPS, DNS), draws a real-time chart for each one, colors every failure by its kind, and keeps a complete log on disk.

It's built for technicians during an activity — a migration, a maintenance window, a fault investigation — who need to see at a glance what is reachable, how fast it answers, and the exact moment it stopped.

![Pingoat main window: six monitors in two folders, each entry with its statistics and its response-time chart on the same row](docs/main-window.png)

---

## Features

- **Many monitors at once**, each on one compact row: its entry (settings and statistics) on the left, its response-time chart on the right; the row height is adjustable
- **Five kinds of check**
  - **Ping (ICMP)** — packet size, Don't Fragment, TTL (a "TTL expired" names the router that answered)
  - **TCP** — is a port open (full handshake, then immediate reset — no data sent)
  - **HTTP / HTTPS** — method, path, expected status, optional regex on the body
  - **DNS** — its own DNS client, A/AAAA/CNAME/MX/TXT/NS/SOA/PTR, UDP or TCP
  - **SOCKS5 proxy** for TCP, HTTP, HTTPS and DNS over TCP (with authentication)
- **Failures colored by kind**: red = no answer, yellow = refused / broken answer, brown = wrong answer, gray = intercepted
- **Transparent-proxy detection**: if a local tool (e.g. ProxyCap) silently takes over a connection, Pingoat notices, marks it and pauses the monitor instead of showing fake results
- **Real time axis**: pauses and outages show their true duration; scroll and zoom **all charts together** to compare monitors at the same moment
- **Organize**: folders for the running monitors, a saved list of destinations (with CSV import), and saved monitors you can start on a whole group of destinations with one click
- **Logs and exports**: complete logs on disk (millisecond timestamps), export of one monitor, a folder or everything into a single zip, with a summary (CSV for Excel + text)
- **Built-in help** in English and Italian
- **No installation**: a single program, also from a shared folder; settings and logs are kept for each Windows user (in `%LOCALAPPDATA%\Pingoat`, or where you choose), with automatic cleanup of old logs
- **No telemetry**: Pingoat only contacts the destinations you monitor

## Screenshots

**Failures and pauses on the real time axis** — above, a monitor paused for about 40 seconds; below, a ping whose timeout is just above the normal response time, so every late answer is a red bar:

![Two chart rows: a pause in the chart, and red bars for lost packets](docs/chart-loss-and-pause.png)

| New monitor (HTTPS) | Settings → Destinations |
|---|---|
| <img src="docs/new-monitor-panel.png" alt="New monitor form for an HTTPS check" width="250"> | <img src="docs/settings-destinations.png" alt="Saved destinations organized in folders" width="560"> |

| Importing destinations from CSV | Settings → General |
|---|---|
| <img src="docs/import-destinations-csv.png" alt="Import CSV dialog with a syntax check" width="420"> | <img src="docs/settings-general.png" alt="Settings file location, and text size with live chart preview" width="560"> |

| Settings → Logging |
|---|
| <img src="docs/settings-logging.png" alt="Logs folder, automatic cleanup by size and age, and the debug log option" width="560"> |

## Requirements

- Windows 10 or 11, 64-bit
- Nothing else: no .NET installation or other software needed

## Download and install

1. Download the latest release archive from **[Releases](../../releases)**.
2. *(Optional, recommended)* Verify the download against the `.sha256` file published with it. In PowerShell:
   ```powershell
   Get-FileHash .\<downloaded zip> -Algorithm SHA256
   ```
   The hash must match the one in the release notes.
3. Extract the zip anywhere (e.g. a folder in Documents, or a shared folder) and run `Pingoat-X.Y.Z.exe`.

> **Windows SmartScreen** may show "Windows protected your PC" because the program is not code-signed. Click **More info → Run anyway**. If in doubt, check the SHA-256 hash first.

To update, extract the new version and run it: settings and logs stay in `%LOCALAPPDATA%\Pingoat` (or wherever you chose in Settings).

> **Coming from 0.31.x or older:** those versions kept `pingoat-settings.json` next to the program. Pingoat now starts with empty settings: open **Settings → Import…** on the old file, then **Save**, to bring back your proxies, destinations and saved monitors.

## Quick start

1. Choose the **Monitor type**, type a host name or IP, press **+ Add monitor**.
2. Watch the chart: the blue line is the response time, colored bars are failures.
3. Use the small buttons next to each chart (**Pause**, **Zoom**, **Log**, **Export**, **Failures**) — or **Pause All / Export all** for everything.
4. Press **Help (F1)** for the full documentation.

## Colors at a glance

| Color | Meaning | Examples |
|---|---|---|
| 🔴 Red — Network | nothing came back in time | timeout, unreachable, TTL expired |
| 🟡 Yellow — Protocol | a clear refusal or a broken answer | connection refused, TLS failure, DNS SERVFAIL |
| 🟤 Brown — Application | it answered, but not what was expected | wrong HTTP status, text not found, DNS NXDOMAIN |
| ⚪ Gray — Intercepted | a local transparent proxy answered instead | monitor paused automatically |
| *(empty)* | no checks at that time | paused, not started yet |

## Accuracy

- Each check is timed with a high-resolution stopwatch; name resolution is done **before** the measurement, so times are the network round trip only.
- Checks follow a fixed cadence and never overlap; the user interface never slows down the measurements.
- Timeouts are verified by Pingoat itself, not by Windows timers.

## Notes

- HTTPS certificates are **not** validated on purpose: Pingoat checks that a service answers, not whether its certificate is trusted.
- Ping (ICMP) and DNS over UDP cannot go through a SOCKS5 proxy (SOCKS5 carries TCP only).
- Running monitors are not saved when Pingoat closes; use **Saved monitors** to restart a set of monitors in one click.

## License

Pingoat is **freeware** by [ryu80](https://github.com/ryu80): free to use, also in companies and on any number of computers. It may be redistributed only as the original, unmodified release archive, free of charge. The source code is not public. See [LICENSE](LICENSE) for the full terms.

## Feedback

Bug reports and suggestions are welcome in **[Issues](../../issues)**. When reporting a problem, please include the Pingoat version (shown under the goat and in the window title) and, if possible, the debug log (*Settings → Logging → Write a debug log*).
