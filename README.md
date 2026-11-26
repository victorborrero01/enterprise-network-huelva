# Enterprise Multi-Site Network — TechHuelva S.L.

Design, implementation and verification of a multi-site enterprise network in Cisco Packet Tracer 9.0. A fictional company, TechHuelva S.L., has a headquarters in Huelva and a branch in Sevilla connected by an IPsec VPN. The goal was to build and document a realistic network using technologies from the CCNA curriculum, and to be explicit about what was verified and what the simulator could not reproduce.

![Network topology](docs/network-topology.png)

## Environment

| Parameter | Value |
|---|---|
| Simulator | Cisco Packet Tracer 9.0 |
| Border routers | R-HUE, R-SEV — Cisco 1941 (IOS 15.1(4)M4) |
| Core switch | SW-CORE — Catalyst 3650-24PS (layer 3) |
| Distribution / access | Catalyst 2960-24TT |
| Sites | Headquarters (Huelva), branch (Sevilla), DMZ, simulated Internet |

## Methodology

1. **Design** — Scenario, IP addressing plan and technology selection
2. **Implementation** — Incremental configuration, one technology at a time
3. **Verification** — `show` commands and connectivity tests for each feature
4. **Documentation** — Evidence collection, limitations and formal report

## Implementation Summary

| # | Feature | Result | Status |
|---|---|---|---|
| 1 | VLANs and trunks | Departmental segmentation on all switches | ✅ Verified |
| 2 | EtherChannel | Po1 and Po2 up (static mode) | ✅ Verified |
| 3 | Rapid PVST+ | SW-CORE is root for all VLANs | ✅ Verified |
| 4 | HSRP | Configured on a single member | 🟡 Partial |
| 5 | Multi-area OSPF | Area 0 (HQ) and area 1 (branch), R-SEV as ABR | ✅ Verified |
| 6 | IPsec site-to-site | IKE phase 1 and 2 up, traffic encrypted | ✅ Verified |
| 7 | NAT/PAT | HQ and branch hosts translated to 200.0.0.1 | ✅ Verified |
| 8 | ACL segmentation | Permitted and blocked flows behave as designed | ✅ Verified |
| 9 | DMZ | Reachable from the LAN, blocked towards the LAN | ✅ Verified |
| 10 | QoS on the WAN link | Policy applied, no priority traffic generated | 🟡 Partial |
| 11 | Syslog | Messages from several devices on SRV-MON | ✅ Verified |
| 12 | SNMP | Configured, cannot be observed in Packet Tracer | 🟠 Simulator limitation |

## Key Results

- **Multi-area OSPF** with full connectivity between sites; R-SEV is the ABR.
- **IPsec tunnel** (IKEv1, AES, SHA-1, DH group 2) established, with packets encrypted and decrypted in both directions.
- **Access policy** verified in both directions, with ACL hit counters matching the tests:
  - HR cannot reach the servers VLAN
  - the branch reaches the servers only, not IT or HR
  - the DMZ cannot initiate connections to the LAN

## Limitations

Packet Tracer could not reproduce some production behaviour, and the report documents each case instead of hiding it:

- LACP did not bundle between the 3650 and the 2960, so the EtherChannels use static mode.
- SNMP is configured but cannot be observed.
- ACLs are stateless; a stateful firewall would replace them in production.
- The border router and the core are single points of failure.

## Evidence

| Area | File |
|---|---|
| EtherChannel | [etherchannel-summary.png](phase1-switching-routing/evidence/etherchannel-summary.png) |
| Spanning tree | [spanning-tree-vlan10.png](phase1-switching-routing/evidence/spanning-tree-vlan10.png) |
| HSRP | [hsrp-standby-brief.png](phase1-switching-routing/evidence/hsrp-standby-brief.png) |
| OSPF neighbours | [rhue-ospf-neighbor.png](phase1-switching-routing/evidence/rhue-ospf-neighbor.png) |
| IPsec phase 1 | [ipsec-isakmp-sa.png](phase2-wan-security/evidence/ipsec-isakmp-sa.png) |
| IPsec phase 2 | [ipsec-sa-detail.png](phase2-wan-security/evidence/ipsec-sa-detail.png) |
| NAT translations | [nat-translations.png](phase2-wan-security/evidence/nat-translations.png) |
| ACL counters | [acl-list.png](phase2-wan-security/evidence/acl-list.png) |
| QoS policy | [qos-policy-serial.png](phase2-wan-security/evidence/qos-policy-serial.png) |
| Syslog | [syslog-srv-mon.png](phase2-wan-security/evidence/syslog-srv-mon.png) |

## Repository Structure

```
enterprise-network-huelva/
├── README.md
├── docs/
│   └── network-topology.png
├── packet-tracer/
│   └── techhuelva-network.pkt
├── phase1-switching-routing/
│   └── evidence/
├── phase2-wan-security/
│   └── evidence/
└── report/
    ├── main.tex
    └── network_report.pdf
```

The Packet Tracer project (`.pkt`) contains the complete final network. Open it with Cisco Packet Tracer 9.0.

## Full Report

The complete report (design, verification, limitations and configuration excerpts) is available as a PDF:

📄 [network_report.pdf](report/network_report.pdf)

## Disclaimer

This project was built in a simulated environment for educational purposes only. All devices are virtual and no real systems or production data were involved.

## About

Víctor Borrero — 4th year Computer Engineering student at Universidad de Huelva, specializing in Networks and Cybersecurity. Holder of all three CCNA v7 certifications.

[victorba0201@gmail.com](mailto:victorba0201@gmail.com)
