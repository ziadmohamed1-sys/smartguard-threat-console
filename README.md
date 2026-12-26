# SmartGuard Threat Console

A single-file, offline demo of the SmartGuard response loop. Open `index.html` in a browser and pick an attack: the detection rule fires, the alert goes out, the firewall rule goes in, and the recovery waits for a person to approve it.

No server, no build step, no network calls. Everything runs in the page.

## What this is

SmartGuard is my capstone project. It has two halves:

- **Power layer** — an ESP32 voltage and current monitor with an LCD, a relay and a dashboard.
- **Response layer** — n8n on GNS3: `tshark` watches the traffic, a Telegram alert goes to the admin, `iptables` blocks the source, and unblocking needs a human decision.

This console is a simulation of the response half. It is the part that is hard to show in a screenshot, so I built something you can click.

## The loop

1. **Detect** — four rules, each one a count inside a short time window, checked against every packet in the stream.
2. **Alert** — what fired, from which address, and the rule that caught it, in the shape of the Telegram message the admin would get.
3. **Block** — an `iptables` DROP for the source at the edge firewall, written into the rule list on screen.
4. **Recover** — nothing unblocks itself. The block stays until an admin approves, and you can refuse the recovery and keep the source blocked.

## The four scenarios

| # | Attack | Rule | Fires on | Source in the demo |
| --- | --- | --- | --- | --- |
| 1 | Port scan | `PORT-SCAN-01` | 8+ distinct destination ports from one source within 10 s | 203.0.113.42 → SRV-01, 16 ports |
| 2 | SSH brute force | `BRUTE-SSH-01` | 5+ failed SSH logins from one source within 30 s | 198.51.100.77 → SRV-01:22, 14 attempts |
| 3 | Lateral movement | `LATERAL-01` | An internal host opens SMB (445) or RDP (3389) to 2+ internal hosts within 20 s | WS-ADMIN → SRV-01, SG-CORE, ESP32-PWR |
| 4 | Service flood | `FLOOD-01` | 60+ packets to one service within 5 s | 192.0.2.201 → SRV-01:443, 96 SYNs |

The addresses are from the reserved documentation ranges (RFC 5737), so nothing here points at a real host.

## Run it locally

1. Download `index.html`.
2. Open it in any modern browser — double-clicking the file is enough.

There is nothing to install and nothing to configure. It also works offline, from a USB stick, or attached to an email.

Optional URL parameters, useful for screenshots and for a demo that has to be quick:

| Parameter | What it does |
| --- | --- |
| `?scenario=scan` | Opens with a scenario already running. One of `scan`, `brute`, `lateral`, `flood`. |
| `&ms=8000` | Fast-forwards the run by that many simulated milliseconds. |
| `&approve=yes` | Answers the recovery prompt at the end: `yes` approves, `no` keeps the source blocked. |

For example: `index.html?scenario=lateral&ms=9000&approve=no`

## What is simulated, and what is not

Being precise about this matters more than the demo looking impressive:

- **Simulated:** the traffic, the site's power readings, and the clock. Every line in the packet log is generated in the browser from the scenario you pick.
- **Follows the design:** the rule logic, the block step and the shape of the Telegram alert. The exact command strings and message wording are this console's rendering of them.
- **Computed, not scripted:** every count and timing on the strip is worked out from the synthetic packet stream. Nothing is set to a nice-looking number.
- **The response time figure:** the drop from about 5 minutes to under 20 seconds is my own estimate for the manual alternative, not a measured benchmark. It is labelled that way on the page.

The numbers a real deployment would need — how often the rules false-positive, how long the block takes to bite, what the sensor misses — are not in here, because I have not measured them on a live network.

## Technologies

- HTML, CSS and plain JavaScript (one ES module), all inlined into a single file.
- Inline SVG for the site topology, with dots animated along the routes.
- `requestAnimationFrame` drives the simulation clock; events and scheduled responses are consumed in time order, so a block takes effect on the packets that arrive after it, not before.
- No dependencies, no framework, no build step, no network requests.

A hosted React/TypeScript build of this console shares the same detection module, so both versions run identical logic.

## Repository layout

```
index.html    the whole console, self-contained
README.md     this file
.gitignore    what stays out of the repo
```

## Status

Capstone project, 2026. Simulation only: no live network is touched, and the demo is not a monitoring tool.
