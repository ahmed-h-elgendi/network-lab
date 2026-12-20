# Network Lab — Two-Branch Enterprise Network (Cisco Packet Tracer)

Capstone lab from the IT Gate Academy infrastructure track. A multi-branch network for two sites, Cairo and Alexandria, built and tested in Cisco Packet Tracer: four VLANs at each branch, redundant gateways, routing between branches, internet access through NAT, and Layer 2 hardening on the access layer.

**Environment:** Cisco Packet Tracer
**Scope:** design, configuration and end-to-end testing, done as part of the CCNA practical work

## Topology

```mermaid
graph TB
  subgraph Cairo["Cairo branch"]
    R1["Router 1"]
    MLS1["Multilayer switch 1<br/>HSRP gateway + Layer 3 switching"]
    AS1["Access switch 1"]
    AS2["Access switch 2"]
    R1 --- MLS1
    MLS1 --- AS1
    MLS1 --- AS2
  end
  subgraph Alexandria["Alexandria branch"]
    R2["Router 2"]
    MLS2["Multilayer switch 2<br/>HSRP gateway + Layer 3 switching"]
    AS3["Access switch 3"]
    R2 --- MLS2
    MLS2 --- AS3
  end
  R1 ===|"WAN link / OSPF"| R2
```

Devices: 2 routers, 2 multilayer switches, 3 Layer 2 access switches.

## VLANs

| VLAN | Purpose |
| --- | --- |
| 10 | User VLAN |
| 20 | User VLAN |
| 30 | User VLAN |
| 40 | User VLAN |
| Server VLAN | Dedicated VLAN holding the DHCP server; clients reach it through DHCP relay |

## What was configured

**VLANs and trunking.** The four user VLANs and the server VLAN were created on the switches, with access ports assigned to their VLAN and 802.1Q trunks carrying all VLANs between access switches, multilayer switches and routers.

**Inter-VLAN routing.** Both Router-on-a-Stick (subinterfaces on the router) and Layer 3 switching on the multilayer switches were configured and compared.

**Spanning Tree.** STP and Rapid-PVST configured for loop prevention on the switched topology.

**First-hop redundancy.** HSRP configured on the two multilayer switches, giving each VLAN an active and a standby gateway so a single switch failure does not take the VLAN down.

**Routing between branches.** OSPF configured between the Cairo and Alexandria routers so each branch learns the other branch's networks dynamically.

**DHCP with relay.** A server on the server VLAN provides addressing for the client VLANs. Because the DHCP server is not on the client VLANs, DHCP relay was configured on the gateways so broadcast DHCP requests reach it.

**NAT and PAT.** Static NAT for a published internal host and PAT (overload) so the internal networks share the outside address for outbound traffic.

**ACLs.** Access control lists applied to control which traffic is permitted between VLANs and towards the outside.

**Layer 2 hardening.**
- Port security on access ports, limiting the MAC addresses allowed per port
- DHCP snooping, with trusted ports facing the DHCP server and untrusted ports facing clients
- Dynamic ARP Inspection, using the DHCP snooping binding table to drop spoofed ARP entries

## Verification

- End-to-end connectivity tested across every VLAN and between both branches with `ping`
- Paths confirmed with `traceroute`
- HSRP state checked (active/standby per VLAN)
- OSPF neighbour adjacencies and learned routes checked
- NAT translations verified from inside to outside
- Port security, DHCP snooping and DAI tested by attempting the traffic they are meant to block

## Notes

This repository documents the lab as it was completed. The configuration files and the Packet Tracer `.pkt` file are not included here; the README records the design, the features configured and how each was verified.
