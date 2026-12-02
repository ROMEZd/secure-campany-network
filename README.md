# Secure Company Network System

Graduation project (Computer Engineering, Karabük University, 2026): design and simulation of a secured enterprise network in Cisco Packet Tracer. The scenario is a company of 600 employees relocating to a new three-floor building.

**Advisor:** Dr Bilal Yousfi

## What it includes

- **Hierarchical design:** core, distribution and access layers (Catalyst 3850 core, Catalyst 2960 access switches)
- **Firewalls:** Cisco ASA with Outside, Inside and DMZ zones, and traffic rules between them
- **VLAN segmentation:** Management (VLAN 10), LAN (VLAN 20), WLAN (VLAN 50), VoIP (VLAN 70), and a blackhole VLAN (199)
- **Routing and high availability:** OSPF, HSRP gateway redundancy, EtherChannel link aggregation, and dual ISP connections
- **Services:** DHCP, DNS, FTP, Web, Email and NAS servers placed in the DMZ
- **Wireless:** wireless LAN controllers and access points (CAPWAP)
- **VoIP:** IP phones with SIP, RTP and QoS marking
- **Security:** SSH-only remote access, access control lists, and a password and change-management policy

## Testing

Connectivity, DHCP, DNS, internet access, NAT, VoIP calls, redundancy failover and firewall policies were tested. For example, unauthorised SSH access is blocked by an ACL, and authorised remote access works.

## How to open

1. Install Cisco Packet Tracer.
2. Open `secure-company-network.pkt`.

## Screenshots

![Physical topology](topology.png)

## Documentation

The full report (design, configuration, testing and appendices) is in `RAMADANE_DOUBA_project_report.pdf`.

## Author

Ramadane Douba · [LinkedIn](https://www.linkedin.com/in/ramadane-douba-48b4732b4)
