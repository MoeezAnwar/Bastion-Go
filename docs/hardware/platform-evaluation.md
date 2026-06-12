# Hardware Platform Evaluation

**Status:** Not started — Phase 1 Research  
**Last updated:** 2026-06-12

---

## Selection Criteria

| Criterion | Weight | Notes |
|---|---|---|
| OpenWRT upstream support | High | Must not depend on unmaintained forks |
| Dual Gigabit Ethernet | Required | WAN and LAN ports |
| WireGuard throughput | High | Target: >200 Mbps |
| RAM | Medium | 2GB minimum; 4GB preferred for Suricata |
| USB-C power | Medium | Must run on standard 5V/3A charger |
| Form factor | Medium | Target: smaller than a deck of cards |
| Community / availability | Medium | Must be purchasable reliably |
| Cost | Medium | Target: prototype BOM under $100 |

---

## Candidates

### NanoPi R4S
- **SoC:** Rockchip RK3399 (dual Cortex-A72 + quad Cortex-A53)
- **RAM:** 4GB LPDDR4
- **Networking:** Dual GbE (PCIe + USB 3.0)
- **Power:** USB-C 5V/3A
- **OpenWRT:** Upstream support present
- **Evaluation status:** Not benchmarked

### NanoPi R5S
- **SoC:** Rockchip RK3568 (quad Cortex-A55)
- **RAM:** 4GB LPDDR4
- **Networking:** 1x GbE + 2x GbE via USB 3.0
- **Power:** USB-C 5V/3A
- **OpenWRT:** Support status to be confirmed
- **Evaluation status:** Not benchmarked

### Raspberry Pi CM4
- **SoC:** Broadcom BCM2711 (quad Cortex-A72)
- **RAM:** 1–8GB LPDDR4
- **Networking:** Requires carrier board with dual GbE
- **Power:** Depends on carrier board
- **OpenWRT:** Supported
- **Evaluation status:** Not benchmarked

### Raspberry Pi CM5
- **SoC:** Broadcom BCM2712 (quad Cortex-A76)
- **RAM:** 2–16GB LPDDR4X
- **Networking:** Requires carrier board with dual GbE
- **Power:** Depends on carrier board
- **OpenWRT:** Support status to be confirmed
- **Evaluation status:** Not benchmarked

---

## Evaluation Plan

1. Confirm OpenWRT upstream support for each candidate
2. Flash OpenWRT and verify dual-interface operation (WAN client + LAN AP)
3. Benchmark WireGuard throughput (iperf3 over tunnel, both directions)
4. Measure idle and loaded power draw via USB-C power meter
5. Test AdGuard Home + WireGuard concurrent operation for stability
6. Record results in this document

---

## Decision

*Pending evaluation. Will be recorded here with rationale once complete.*
