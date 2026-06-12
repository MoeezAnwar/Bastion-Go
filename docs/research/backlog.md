# Research Backlog

**Status:** Active — Phase 1  
**Last updated:** 2026-06-12

Items here represent open questions that must be answered before committing to architectural or hardware decisions. Each item has questions, risks, and evaluation criteria.

---

## Networking Stack

### OpenWRT

**Questions**
- Which OpenWRT release branch is most appropriate (stable vs. snapshot)?
- What is the recommended build system setup (ImageBuilder vs. full buildroot)?
- Which packages are required for WireGuard, AdGuard Home, and OLED support?
- How does OpenWRT handle WAN client mode (sta) + LAN AP mode simultaneously on a single radio?
- What is the recommended method for overlay filesystem management (persistent config across firmware upgrades)?
- Does OpenWRT support USB-C gadget mode for initial configuration?

**Risks**
- Hardware support in OpenWRT may lag for newer SBCs (NanoPi R5S, RPi CM5)
- Some SBCs have downstream OpenWRT forks that may not merge upstream — lock-in risk
- Wi-Fi driver quality varies significantly; some chipsets have poor AP+client concurrency

**Evaluation Criteria**
- Upstream OpenWRT support (not a downstream fork)
- Active package ecosystem for required services
- Reproducible build system
- Community documentation quality

---

### WireGuard

**Questions**
- Is WireGuard included in the default OpenWRT kernel for target hardware, or does it require a module?
- What is the performance ceiling (Mbps throughput) on each candidate SBC at full encryption?
- How should peer configuration be stored and protected on-device?
- What is the correct kill-switch implementation in OpenWRT iptables/nftables for WireGuard?
- How does roaming (changing upstream network) affect WireGuard session continuity?

**Risks**
- Kill-switch implementation bugs could allow traffic bypass
- WireGuard roaming behavior on mobile networks is not fully tested
- Key storage in plaintext on flash is a security concern

**Evaluation Criteria**
- Throughput: target >200 Mbps on primary SBC candidate
- Kill-switch: verified via packet capture that no traffic bypasses tunnel
- Key management: path to secure key storage without user complexity

---

### AdGuard Home

**Questions**
- Does AdGuard Home run acceptably on the candidate SBCs (RAM, CPU overhead)?
- What is the recommended DNS upstream configuration (DoH vs. DoT vs. DNSCrypt)?
- How should AdGuard Home be configured as the system DNS resolver in OpenWRT?
- What blocklists are appropriate for a privacy-focused default configuration?
- How are blocklist updates managed without breaking offline operation?
- Can AdGuard Home be configured to always use a specific upstream when VPN is down (DNS leak prevention)?

**Risks**
- AdGuard Home memory footprint may be significant on lower-RAM SBCs
- DNS leak scenarios if AdGuard Home crashes or restarts
- Blocklist update frequency may cause DNS unavailability

**Evaluation Criteria**
- Memory footprint under 128MB idle
- DNS query latency: median <10ms on LAN
- Verified DNS leak prevention under VPN failure conditions
- Blocklist update mechanism that doesn't interrupt resolution

---

### Suricata IDS/IPS

**Questions**
- Can Suricata run inline (IPS mode) on the candidate SBCs without unacceptable throughput loss?
- What ruleset is appropriate for a travel gateway (ET Open, Snort Community)?
- How should Suricata be integrated with OpenWRT's packet processing pipeline?
- What is the resource overhead (CPU, RAM) at typical home/travel traffic levels?
- Is Suricata necessary for v1, or should it be deferred to v2?

**Risks**
- Suricata IPS mode adds significant CPU overhead — may be unsuitable for lower-power SBCs
- Rule management is complex; poor rules can cause false positives blocking legitimate traffic
- Suricata may be overkill for the target user and add latency/complexity without clear user benefit

**Evaluation Criteria**
- IPS mode throughput: must not reduce WireGuard throughput below 100 Mbps on target hardware
- Resource overhead: must leave sufficient headroom for other services
- Decision: defer to Phase 2 if resource constraints are confirmed

---

## Hardware Platforms

### NanoPi R4S

**Questions**
- Is there upstream OpenWRT support with active maintenance?
- What is the measured WireGuard throughput (software crypto)?
- How does the 4GB RAM compare to minimum requirements for all planned services?
- What is the USB-C power requirement and power consumption under load?
- Is there a case or enclosure design available?

**Risks**
- Rockchip RK3399 is an older SoC; long-term support unknown
- FriendlyElec is a small vendor — long-term hardware availability uncertain

**Evaluation Criteria**
- OpenWRT upstream support confirmed
- WireGuard throughput >200 Mbps
- Stable at sustained load under 5W
- Available for purchase from multiple distributors

---

### NanoPi R5S

**Questions**
- Is there upstream OpenWRT support (RK3568 may be newer than upstream support)?
- USB 3.0 ports — useful for additional network adapters?
- How does it compare to R4S in WireGuard and Suricata performance?
- Power consumption difference vs. R4S?

**Risks**
- Newer SoC may have less mature OpenWRT support
- More expensive than R4S — cost trade-off for v1 prototypes

**Evaluation Criteria**
- Same as R4S above
- Clear performance advantage over R4S if higher cost

---

### Raspberry Pi CM4

**Questions**
- Which carrier board is most appropriate (dual GbE required — which boards support this)?
- Is OpenWRT well-supported on CM4?
- USB 3.0 available for additional network adapter?
- What is WireGuard throughput on CM4 at 1.5GHz?
- How does CM4's broadcom Wi-Fi behave in AP+client mode?

**Risks**
- CM4 supply availability has historically been constrained
- Requires carrier board — higher total cost and physical size
- Broadcom Wi-Fi driver (brcmfmac) has known limitations in AP mode
- SoC is older (Cortex-A72); CM5 may be a better target

**Evaluation Criteria**
- Carrier board with dual GbE and compact form factor available
- OpenWRT with stable Wi-Fi AP mode
- Total cost (CM4 + carrier) competitive with NanoPi options

---

### Raspberry Pi CM5

**Questions**
- What is the current OpenWRT support status for CM5?
- CM5 uses RP1 I/O controller — how does this affect PCIe and USB?
- Is dual GbE available on CM5 carrier boards?
- What is the performance uplift over CM4 for crypto workloads?

**Risks**
- CM5 is newer — OpenWRT support may be incomplete
- Limited carrier board options at time of research
- Higher cost than CM4

**Evaluation Criteria**
- OpenWRT support available or on clear roadmap
- Dual GbE carrier board available
- Performance advantage over CM4 justified by cost and availability

---

## Manufacturing

### PCB Strategy

**Questions**
- What PCB manufacturer is appropriate for small-batch prototype runs (10–50 units)?
- What design tools should be used (KiCad vs. Altium)?
- What are the minimum layer count and trace requirements for a board with GbE and USB-C power delivery?
- Should the custom PCB use a compute module or integrate the SoC directly?

**Risks**
- Custom SoC integration requires significant RF and signal integrity expertise
- Compute module approach (CM4/CM5 compatible) reduces risk but increases cost and size
- Long PCB lead times can delay prototyping

**Evaluation Criteria**
- Prototype PCBs available within 2 weeks from design submission
- Manufacturer supports OSHW or allows open publication of design files
- BOM cost target: under $80 for the main board at 100-unit volume

---

### Enclosure Strategy

**Questions**
- What manufacturing method is appropriate for prototype (FDM vs. SLA vs. CNC machined)?
- What method is appropriate for small production runs (injection molding vs. CNC vs. resin)?
- What are the thermal requirements — does the enclosure need passive heat dissipation features?
- What form factor is acceptable (target: fits in jeans pocket)?
- What connectors must be externally accessible (USB-C power, WAN Ethernet, LAN Ethernet, USB-A)?

**Risks**
- Injection molding has high tooling cost — only viable at volume
- FDM prototypes may not have acceptable finish quality for user testing
- Thermal management in a sealed enclosure can cause throttling under sustained load

**Evaluation Criteria**
- Prototype enclosure: FDM or SLA printable from published design files
- Target dimensions: under 100mm × 60mm × 25mm
- External access to all required ports without modification

---

### Battery Strategy

**Questions**
- What battery chemistry is most suitable (LiPo vs. Li-ion 18650)?
- What battery management IC supports USB-C PD input + load output simultaneously?
- What is the target runtime (goal: 8 hours at typical load)?
- Are there regulatory considerations for shipping a device with an integrated battery?
- What is the charge time target?

**Risks**
- Battery integration significantly increases design complexity and regulatory burden
- Shipping lithium batteries has restrictions — affects distribution model
- Thermal safety in a sealed enclosure with a battery is a serious design constraint
- This is explicitly a future-phase feature — premature optimization risk

**Evaluation Criteria**
- Battery integration deferred to Phase 5 unless a simple off-the-shelf solution exists
- Any integrated battery must have overcharge/overdischarge and short-circuit protection
- Target: 8hr runtime at <3W average draw
