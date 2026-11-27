# Secure Multi-Site Network: pfSense Site-to-Site IPsec VPN

## Objective
Connect a Head Office (HQ) and a Branch office over an untrusted "internet"
link using an encrypted site-to-site IPsec VPN, built with two pfSense
firewalls in VirtualBox.

## Tools
VirtualBox, pfSense CE 2.9.2, Kali Linux (test PC), Wireshark

## Topology
[Kali / HQ-PC] -- HQ-LAN -- [HQ-FW] ==== IPsec (IKEv2) ==== [BR-FW] -- BR-LAN
 192.168.10.50              WAN 198.51.100.1   WAN-LINK   WAN 198.51.100.2   192.168.20.0/24

![Network topology](screenshots/topology.png)

## IP Addressing
| Device | Interface | Address |
|---|---|---|
| HQ-FW | WAN (em1) | 198.51.100.1/30 |
| HQ-FW | LAN (em0) | 192.168.10.1/24 |
| BR-FW | WAN (em1) | 198.51.100.2/30 |
| BR-FW | LAN (em0) | 192.168.20.1/24 |
| Kali (test PC) | eth0 | 192.168.10.50/24 (HQ) or 192.168.20.50/24 (Branch) |

## VPN Parameters
| Parameter | Value |
|---|---|
| Key exchange | IKEv2 |
| Authentication | Mutual pre-shared key (not published) |
| Phase 1 | AES-256, SHA-256, DH group 14 (2048-bit), lifetime 28800 s |
| Phase 2 | ESP, AES-256, SHA-256, PFS group 14, lifetime 3600 s |
| HQ-FW tunnel networks | Local 192.168.10.0/24, Remote 192.168.20.0/24 |
| BR-FW tunnel networks | Local 192.168.20.0/24, Remote 192.168.10.0/24 |

## Firewall Rules
| Firewall | Tab | Action | Protocol | Source | Destination | Purpose |
|---|---|---|---|---|---|---|
| HQ-FW | IPsec | Pass | Any | Any | Any | Allow traffic from the tunnel |
| BR-FW | IPsec | Pass | Any | Any | Any | Allow traffic from the tunnel |
| Both | WAN | Default deny | - | - | - | All unsolicited inbound traffic blocked |
| Both | LAN | Default allow | Any | LAN net | Any | Users can reach the network |

## Test Results
| Test | Result | Evidence |
|---|---|---|
| WAN-LINK layer 2 (ARP) | HQ-FW MAC learned by BR-FW | screenshots/arp.png |
| IKE SA | Established | screenshots/established.png |
| Child SA | Installed, 10 packets in and 10 out | screenshots/ipsec-status-bytes.png |
| Branch to HQ ping | 4/4 replies, 0% loss, TTL 63 | screenshots/ping_through_vpn.png |
| Wireshark `esp` | Encrypted packets with SPIs, no readable ICMP | screenshots/Wireshark_2.png |
| Wireshark `isakmp` | IKE keepalive messages on UDP 500 | screenshots/isakmp.png |

## Evidence

### Tunnel configuration
![HQ-FW VPN tunnel](screenshots/hq-fw-vpn-tunnel.png)
![BR-FW VPN tunnel](screenshots/br-fw-vpn-tunnel.png)

### Tunnel established
![IPsec established](screenshots/ipsec-established.png)
![IPsec status with traffic counters](screenshots/ipsec-status-bytes.png)

### Connectivity test
![Ping through VPN](screenshots/ping-through-vpn.png)

### Encrypted traffic in Wireshark
![ESP packets](screenshots/wireshark-esp.png)
![ESP packet detail](screenshots/wireshark-esp-packet.png)
![ISAKMP keepalives](screenshots/wireshark-isakmp.png)

### Firewall rules
![HQ-FW IPsec rule](screenshots/hq-fw-ipsec-rule.png)
![BR-FW IPsec rule](screenshots/br-fw-ipsec-rule.png)

### Troubleshooting
![Ping failed before IPsec rule](screenshots/troubleshooting-ping-fail.png)

## Troubleshooting Log
| Problem | Cause | Fix |
|---|---|---|
| Kali could not reach the firewall | The VM's network adapters were attached in a different order than expected, so the LAN sat on the wrong virtual network | Matched MAC addresses in pfSense with VirtualBox and swapped the adapter names |
| Clone (BR-FW) rejected the default login | The clone inherited HQ-FW's changed admin password | Reset it from the console, option 3 |
| Ping to the other firewall's WAN failed | pfSense blocks inbound ICMP on WAN by default | Confirmed connectivity through the ARP table instead |
| Tunnel established but pings failed | No pass rule on the IPsec tab of BR-FW (rule had been added on WAN) | Added Pass/Any/Any/Any on the IPsec tab and removed the WAN rule |
| Installer would not start | VM was set to 32-bit | Changed the VM type to FreeBSD (64-bit) |

## Lessons Learned
- An established IKE tunnel does not mean data flows: Phase 2 and firewall rules must also be correct.
- Always verify interface-to-MAC mapping after cloning a VM.
- Rules for traffic coming out of a tunnel go on the IPsec tab, not the WAN tab.
