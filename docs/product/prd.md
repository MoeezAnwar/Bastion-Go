# Product Requirements Document — Bastion Go

**Version:** 0.1 (Pre-prototype)  
**Status:** Draft  
**Last updated:** 2026-06-12

---

## Problem Statement

Public and shared networks are fundamentally untrustworthy. Hotel Wi-Fi, airport hotspots, and conference networks expose connected devices to DNS snooping, MITM attacks, malicious domains, and passive traffic surveillance. Existing solutions require per-device VPN configuration, technical knowledge, or subscription services that don't protect all devices simultaneously.

Bastion Go solves this by acting as a portable trusted gateway — plug it in, connect your devices to it, and they are protected by default.

---

## User Personas

### Alex — The Road Warrior
- Travels 3–4 weeks per month for work
- Connects to hotel and airport Wi-Fi constantly
- Corporate laptop on company VPN, personal phone not protected
- Wants protection for all devices without managing configurations
- Non-technical on networking; expects it to "just work"

### Jordan — The Remote Worker
- Works from cafés, co-working spaces, and Airbnbs
- Handles sensitive client work on a laptop
- Aware of network risks but not a security expert
- Wants a hardware solution that doesn't slow down their workflow

### Sam — The Privacy-Conscious User
- Security enthusiast or IT professional
- Wants visibility into what's being blocked and what's connecting
- Will read logs, adjust blocklists, and tune configuration
- Values transparency and open-source components

### Morgan — The Student
- Uses campus Wi-Fi heavily
- Budget-conscious; wants a one-time cost solution
- Wants privacy from institutional surveillance
- May have multiple devices (laptop, phone, tablet)

---

## Primary Use Cases

1. **Connect to untrusted Wi-Fi** — user plugs in Bastion Go, connects it to hotel/café Wi-Fi, and all personal devices connect to Bastion Go's SSID instead.
2. **DNS filtering** — malicious domains, trackers, and ad networks are blocked at the DNS layer for all connected devices.
3. **VPN tunneling** — all traffic from connected devices is encrypted through a user-configured WireGuard endpoint.
4. **Status at a glance** — OLED display shows VPN state, connection status, and basic threat counts without opening a browser.
5. **Dashboard access** — user opens a browser to view connected devices, blocked queries, and configure settings.

---

## Success Criteria

### MVP (Phase 2 — Software Prototype)
- Device boots and connects to upstream Wi-Fi in under 60 seconds
- All connected device DNS queries pass through AdGuard Home
- WireGuard VPN tunnel is active and all traffic is routed through it
- Kill-switch prevents traffic from bypassing tunnel
- Dashboard loads over LAN HTTPS within 3 seconds
- OLED displays VPN status and IP address

### v1.0 (Phase 3 — Hardware Prototype)
- Fits in a jacket pocket or small pouch
- Runs on USB-C power (phone charger, laptop port)
- Setup takes under 5 minutes for a non-technical user
- Stable for 24+ hours continuous operation

---

## Functional Requirements

### Networking
- FR-N1: Device must support dual-role: WAN client (connects to upstream) + LAN AP (broadcasts trusted SSID)
- FR-N2: All DNS queries from LAN devices must be intercepted and resolved by AdGuard Home
- FR-N3: WireGuard VPN configuration must be user-configurable via dashboard
- FR-N4: Kill-switch must be enabled by default; VPN down = no LAN internet access
- FR-N5: DNS must never resolve via upstream DNS — only AdGuard Home with DoH/DoT upstream

### Dashboard
- FR-D1: Web UI accessible from LAN on port 443 (HTTPS)
- FR-D2: Display connected devices by hostname and IP
- FR-D3: Display AdGuard Home query statistics (blocked/allowed counts)
- FR-D4: Allow WireGuard peer configuration (public key, endpoint, allowed IPs)
- FR-D5: Show VPN tunnel status (connected, disconnected, bytes transferred)

### Display
- FR-X1: OLED shows VPN status (connected/disconnected)
- FR-X2: OLED shows LAN IP address
- FR-X3: OLED shows blocked query count (rolling)

### Security
- FR-S1: Dashboard must not be accessible from WAN interface
- FR-S2: Default credentials must be changed on first boot
- FR-S3: No remote telemetry or data collection without explicit opt-in

---

## Non-Functional Requirements

- NFR-1: Dashboard page load under 3 seconds on LAN
- NFR-2: DNS query latency added by AdGuard Home under 10ms median
- NFR-3: WireGuard handshake within 3 seconds of device boot
- NFR-4: Device draws under 5W continuous (USB-C power budget)
- NFR-5: Firmware build must be reproducible from source
- NFR-6: All software components must be open-source or have permissive licenses

---

## Out of Scope for v1

- SSL/TLS inspection
- Per-device traffic quotas or QoS
- Cloud management or remote access
- Mobile companion app
- Battery integration
- Multi-site or fleet management

---

## Future Opportunities

- **Organization mode** — centrally managed fleet of Bastion Go devices for corporate travel programs
- **Threat intelligence** — integration with threat feeds for blocklist updates
- **VPN provider integrations** — pre-configured profiles for popular commercial VPN services
- **Cellular uplink** — built-in LTE/5G modem for fully self-contained operation
- **Encrypted storage** — local storage for configuration backups and logs with hardware encryption

---

## License Considerations

Software stack components to evaluate for license compatibility:

| Component | License |
|---|---|
| OpenWRT | GPL-2.0 |
| WireGuard (kernel) | GPL-2.0 |
| AdGuard Home | GPL-3.0 |
| Suricata | GPL-2.0 |

Custom code will be released under GPL-3.0 or MIT depending on component. Hardware files under CERN OHL-S v2.

Final license selection to be documented in Phase 1.
