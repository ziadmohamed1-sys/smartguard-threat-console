# SmartGuard Threat Console

An interactive, single-file demo of SmartGuard: what happens when a device on a small site's network goes dark, and how the system works out why.

Open `index.html` in a browser. No server, no build step, no network calls. Everything runs in the page.

## What this is

SmartGuard is my capstone project. It has two halves:

- **Power layer** — an ESP32 voltage and current monitor with an LCD, a relay and a dashboard.
- **Response layer** — n8n on GNS3: `tshark` watches the traffic, a Telegram alert goes to the admin, `iptables` blocks the source, and the last resort is cutting a device's power through the relay.

This console is a simulation of the response half, with the n8n workflow itself visible: twelve nodes light up in order as the run progresses, and every panel is stamped with the component that produced it.

## The investigation (what the page opens on)

SRV-01 stops answering. SmartGuard's `device-offline-investigation` workflow takes over:

1. **Sweep** — every device on the VLAN is polled in IP order and comes back up, degraded, down or quarantined, with its address, vendor, role, open ports and latency.
2. **Flows** — the capture is ranked by volume and each flow is compared against a 24-hour baseline. The abnormal ones are called out on a timeline.
3. **Forensics** — the dead device's last packets, plus what changed in the seconds before it went quiet.
4. **Root cause** — a ranked candidate with a score and the evidence chain that points at it, not a verdict.
5. **Decision** — a recommendation, and a human decides. Nothing recovers on its own.

Approving containment writes the `iptables` rule, and if the traffic continues the ESP32 relay cuts the culprit's circuit. Keeping it blocked leaves the device quarantined and the relay armed.

## Attack drills

The second tab runs four attacks against the same topology, each with its own detection rule:

| # | Attack | Rule | Fires on |
| --- | --- | --- | --- |
| 1 | Port scan | `PORT-SCAN-01` | 8+ distinct destination ports from one source within 10 s |
| 2 | SSH brute force | `BRUTE-SSH-01` | 5+ failed SSH logins from one source within 30 s |
| 3 | Lateral movement | `LATERAL-01` | An internal host opens SMB (445) or RDP (3389) to 2+ internal hosts within 20 s |
| 4 | Service flood | `FLOOD-01` | 60+ packets to one service within 5 s |

Addresses come from the reserved documentation ranges (RFC 5737), so nothing points at a real host.

## Run it locally

Download `index.html` and open it in any modern browser. Double-clicking the file is enough. It works offline, from a USB stick, or attached to an email.

## What is simulated, and what is not

Being precise about this matters more than the demo looking impressive:

- **Simulated:** the traffic, the incident, the device statuses and the clock. Every packet, flow and reading is generated in the browser from a scripted scenario.
- **Follows the design:** the workflow order, the rule logic, the block step and the shape of the Telegram alert.
- **Computed, not scripted:** every count, volume, delta and timing on the page is worked out from the synthetic capture. Nothing is set to a nice-looking number.
- **The response-time figure:** the drop from about 5 minutes to under 20 seconds is my own estimate for the manual alternative, not a measured benchmark. It is labelled that way on the page.
- **Not in here:** how often the rules false-positive on a real network, how long a real block takes to bite, or what the sensor misses. Those need a live network, and I have not measured them.

## Technologies

HTML, CSS and plain JavaScript in one file. Inline SVG for the topology, `requestAnimationFrame` for the simulation clock, no dependencies and no network requests. `prefers-reduced-motion` turns the motion off without removing any information.

## Status

Capstone project, 2026. Simulation only: no live network is touched, and the demo is not a monitoring tool.
