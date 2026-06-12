# Development Roadmap

**Last updated:** 2026-06-12

---

## Phase 1 — Research & Architecture *(current)*

**Goal:** Resolve all open questions before writing code or ordering hardware.

- [ ] Select hardware platform (see `docs/hardware/platform-evaluation.md`)
- [ ] Confirm OpenWRT support and build strategy for target hardware
- [ ] Validate WireGuard + AdGuard Home performance targets on selected SBC
- [ ] Define network topology and kill-switch behavior
- [ ] Decide on dashboard technology stack
- [ ] Decide on Suricata scope (v1 vs. v2)
- [ ] Select open-source license for software and hardware
- [ ] Document all decisions as Architecture Decision Records

**Exit criteria:** Hardware selected, software stack confirmed, all Phase 2 risks resolved on paper.

---

## Phase 2 — Software Prototype

**Goal:** Working software stack on selected hardware. No custom hardware yet.

- [ ] OpenWRT image build for target hardware
- [ ] WireGuard peer configuration and kill-switch verified
- [ ] AdGuard Home installed, integrated as system resolver, DNS leak tested
- [ ] Dashboard MVP (device status, VPN config, blocked query count)
- [ ] OLED display integration
- [ ] End-to-end test: all devices connected through tunnel with DNS filtering active

**Exit criteria:** All functional requirements from PRD met. Stable for 24hr continuous operation.

---

## Phase 3 — Hardware Prototype

**Goal:** Real hardware assembly. Ruggedized enough for travel.

- [ ] Off-the-shelf SBC in a 3D-printed enclosure
- [ ] USB-C power tested with common chargers
- [ ] Physical form factor validated for portability
- [ ] Setup walkthrough for non-technical user validated
- [ ] Field test: hotel and café Wi-Fi environments

**Exit criteria:** Device survives a week of real travel use.

---

## Phase 4 — Field Testing

**Goal:** Identify and fix reliability and usability issues in diverse real-world conditions.

- [ ] Multi-environment testing (hotel, airport, café, campus, co-working)
- [ ] Edge cases: captive portals, IPv6 upstreams, enterprise Wi-Fi, cellular tethering
- [ ] Performance under sustained use
- [ ] User experience iteration based on feedback

**Exit criteria:** Zero critical failures over 30 days of continuous use.

---

## Phase 5 — Custom Hardware

**Goal:** Purpose-built hardware, ready for small-scale manufacturing.

- [ ] Custom PCB design (KiCad)
- [ ] Enclosure design (injection mold-ready)
- [ ] Battery integration (BMS + USB-C PD)
- [ ] EMC and power safety validation
- [ ] Manufacturing documentation (BOM, assembly guide, test jig)
- [ ] Small production run (50–100 units)

**Exit criteria:** Reproducible manufacturing process documented and validated.
