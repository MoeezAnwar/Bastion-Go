# Bastion Go

**A portable cybersecurity gateway that creates a trusted network anywhere.**

Bastion Go is a compact, hardware appliance that secures your devices the moment you connect — on hotel Wi-Fi, conference networks, airport hotspots, or any untrusted environment. It sits between your devices and the network, filtering threats, blocking trackers, and routing traffic through a trusted VPN tunnel without requiring any per-device configuration.

---

## Who It's For

| Persona | Problem It Solves |
|---|---|
| Travelers & digital nomads | Hotel and airport Wi-Fi are untrustworthy by default |
| Remote workers | Corporate security posture on the road |
| Students | Campus and café networks expose personal traffic |
| Security-conscious users | Privacy from DNS snooping, trackers, malicious domains |

---

## Features

### In Development
- [ ] Secure travel Wi-Fi gateway (connect upstream, broadcast trusted SSID)
- [ ] WireGuard VPN tunneling for all connected devices
- [ ] DNS-layer filtering via AdGuard Home (ads, trackers, malicious domains)
- [ ] Web-based management dashboard
- [ ] OLED status display (IP, VPN state, threat count)

### Planned
- [ ] Suricata IDS/IPS for deep packet inspection and threat visibility
- [ ] Per-device traffic monitoring and access control
- [ ] Automatic VPN failover and kill-switch
- [ ] Mobile companion app for status and alerts

### Future
- [ ] Custom PCB and compact enclosure
- [ ] Integrated battery (8–12hr operation)
- [ ] Hardware security module for key storage
- [ ] Cloud-managed fleet mode for organizations

---

## Architecture Overview

```
[Upstream Network]
       │
  [WAN Port / USB Adapter]
       │
  [Bastion Go Device]
  ┌────┴────────────────────┐
  │  OpenWRT                │
  │  ├─ WireGuard (VPN)     │
  │  ├─ AdGuard Home (DNS)  │
  │  ├─ Suricata (IDS/IPS)  │
  │  └─ Dashboard (HTTPS)   │
  └────┬────────────────────┘
       │
  [LAN / Wi-Fi AP]
       │
[Your Devices — fully secured]
```

All connected devices benefit from VPN tunneling and DNS filtering without any client-side configuration. The device acts as a transparent security layer.

---

## Hardware Vision

Bastion Go targets small ARM-based SBCs with dual Gigabit Ethernet, sufficient RAM for DNS filtering and IDS workloads, and a form factor that fits in a pocket or laptop bag.

Candidate platforms under evaluation:

- **NanoPi R4S** — RK3399, 4GB RAM, dual GbE, compact
- **NanoPi R5S** — RK3568, 4GB RAM, dual GbE, USB 3.0
- **Raspberry Pi CM4** — broad ecosystem, USB 3.0, requires carrier board
- **Raspberry Pi CM5** — improved compute, newer platform

Long-term goal is a custom PCB with integrated Wi-Fi, USB-C power, battery management, and OLED — purpose-built rather than adapted.

See [`docs/hardware/`](docs/hardware/) for platform evaluation and selection rationale.

---

## Development Roadmap

### Phase 1 — Research & Architecture *(current)*
Define hardware platform, network topology, threat model, and software stack. Validate assumptions before writing code.

### Phase 2 — Software Prototype
Deploy target software stack on selected hardware. Validate performance, integration, and user experience. Harden configuration.

### Phase 3 — Hardware Prototype
Assemble prototype using off-the-shelf SBC. Build enclosure. Validate field use.

### Phase 4 — Field Testing
Real-world usage across diverse network environments. Iterate on UX, reliability, and security posture.

### Phase 5 — Custom Hardware
Design custom PCB. Finalize enclosure. Prepare manufacturing documentation.

---

## Repository Structure

```
Bastion-Go/
├── firmware/           # OpenWRT configuration, packages, build scripts
├── hardware/           # PCB schematics, BOM, electrical design files
├── enclosure/          # 3D models, mechanical drawings, enclosure specs
├── dashboard/          # Web management UI source
├── infrastructure/     # CI/CD, provisioning, deployment tooling
├── manufacturing/      # Assembly docs, test jigs, production guides
└── docs/
    ├── product/        # PRD, user personas, roadmap
    ├── architecture/   # System design, threat model, ADRs
    ├── research/       # Technology evaluation, trade studies
    └── hardware/       # Platform selection, datasheets, evaluation notes
```

---

## Contributing

This project is in early research phase. Contributions are welcome in the form of:

- Hardware platform experience and benchmarks
- OpenWRT configuration and package knowledge
- WireGuard deployment patterns
- AdGuard Home and DNS filtering expertise
- Security research and threat modeling

Please open an issue before submitting large changes. See [`CONTRIBUTING.md`](CONTRIBUTING.md) once published.

---

## License

This project will be released under an open-source license. License selection is part of Phase 1 research — see [`docs/product/prd.md`](docs/product/prd.md).

Hardware design files will be released under [CERN OHL](https://ohwr.org/cern_ohl_s_v2.txt) or equivalent.
