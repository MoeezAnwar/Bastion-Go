# Architecture Overview

**Status:** Draft — Phase 1 Research  
**Last updated:** 2026-06-12

---

## Product Goals

1. Any device connected to Bastion Go is protected by default — no client-side configuration.
2. All DNS queries are filtered before leaving the device.
3. All routed traffic passes through an encrypted VPN tunnel.
4. The user can manage and monitor the device through a local web UI.
5. The device is physically portable and runs on USB-C power.

---

## Non-Goals

- Bastion Go is **not** a full enterprise firewall or UTM appliance.
- Bastion Go is **not** an anonymization tool — it reduces exposure, not identity.
- Bastion Go does **not** protect devices connected directly to the upstream network, only devices connected through it.
- Bastion Go does **not** inspect encrypted application-layer traffic (no SSL inspection).

---

## Threat Model Assumptions

### Assets Being Protected
- DNS query privacy of connected devices
- Network traffic content and metadata of connected devices
- Connected devices from MITM attacks on untrusted networks

### Threats Considered
| Threat | Mitigation |
|---|---|
| Rogue DHCP/DNS on hotel/café Wi-Fi | All DNS routed through AdGuard Home; upstream DNS over DoH/DoT |
| MITM on unencrypted upstream network | WireGuard tunnel encrypts all routed traffic |
| Malicious domain resolution | AdGuard Home blocklists |
| Network-layer intrusion attempts | Suricata IDS/IPS (planned) |
| Physical device compromise | Out of scope for v1 |
| VPN server compromise | Out of scope — user-operated VPN endpoint assumed |

### Out of Scope
- Application-layer vulnerabilities on connected devices
- Compromised VPN endpoints
- Legal jurisdictions and data retention at VPN exit
- Side-channel attacks on the device itself

---

## Deployment Modes

### Mode 1 — Travel Gateway (Primary)
Bastion Go connects to upstream Wi-Fi (hotel, café, airport) via its WAN interface and broadcasts a trusted Wi-Fi SSID on its LAN interface. All connected devices are behind it.

```
[Hotel AP] ---(Wi-Fi/WAN)--- [Bastion Go] ---(Wi-Fi LAN)--- [Laptop, Phone, Tablet]
```

### Mode 2 — Wired Uplink
Bastion Go connects to upstream via wired Ethernet (e.g., hotel room Ethernet port) and shares trusted Wi-Fi.

```
[Ethernet port] ---(WAN)--- [Bastion Go] ---(Wi-Fi LAN)--- [Devices]
```

### Mode 3 — USB Tethering (Future)
Bastion Go uses a mobile phone as upstream via USB tethering.

---

## Networking Flow Concepts

```
Connected Device
  └─ DNS query → AdGuard Home → filtered/resolved → DoH upstream
  └─ IP traffic → WireGuard tunnel → VPN endpoint → internet
```

Key design decisions to be resolved in research phase:
- DNS resolution path when VPN is active vs. down
- Kill-switch behavior: block all traffic vs. fail-open
- Handling captive portals transparently
- Split tunnel vs. full tunnel tradeoffs

---

## Software Stack

| Layer | Component | Status |
|---|---|---|
| Base OS | OpenWRT | Evaluating |
| VPN | WireGuard | Selected |
| DNS filtering | AdGuard Home | Selected |
| IDS/IPS | Suricata | Planned |
| Dashboard | TBD | Not started |
| Display | OLED via SBC GPIO | Planned |

---

## Security Principles

1. **Default deny** — traffic that cannot be tunneled should be dropped, not forwarded.
2. **DNS never leaks** — DNS must always resolve through AdGuard Home regardless of VPN state.
3. **No telemetry** — the device sends no data to external services without explicit user consent.
4. **Local management only** — dashboard is not exposed on the WAN interface.
5. **Minimal attack surface** — only necessary services run; unnecessary ports are closed by default.

---

## Open Questions

- Should the dashboard be accessible over WireGuard for remote management?
- What is the acceptable latency overhead target for IDS/IPS inspection?
- How should captive portal detection work without leaking DNS?
- Should credentials for VPN endpoints be stored in firmware or user-configurable?

These will be resolved during Phase 1 research and documented as Architecture Decision Records (ADRs) in this directory.
