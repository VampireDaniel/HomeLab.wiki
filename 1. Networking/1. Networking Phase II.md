# Building a Secure and Extendable Networking Layer for My Home AI Lab

## Introduction

As part of my home AI lab project, I designed and implemented a secure and functional networking infrastructure to support all backend server operations and remote access. One of the most critical components was enabling safe and encrypted access through OpenVPN, so I can manage my lab from anywhere. In this blog, I’ll walk you through how I built this networking setup step by step, with real topology diagrams and tested configurations.

## Finial Network Architecture

![Finial Network Architecture](img/phase2/final-network.png)


## What i have tried
- Tried UPnP on the Modem to Expose OpenVPN Port (Failed)
- Tried DMZ on the Modem → Forwarding to SDN (Failed)
- Finally success with IPv6 



## Failed in UPnP 

### What I Tried
- Enabled UPnP IGD in my modem & router.
- Hoped that SDN (running OpenVPN server) could auto-map port 1194 via UPnP to the public network.

### Why It Usually Fails
#### Double NAT (Carrier-Grade NAT, CGNAT)
- Topology: OpenVPN server → SDN → Modem (NAT) → ISP NAT (CGNAT) → Internet.
- UPnP can only manipulate the NAT device it directly sees (the modem). But beyond the modem, there is ISP CGNAT (e.g., you had 100.65.x.x). That layer of NAT is not under your control. External packets never even reach your modem.
#### UPnP IGD Works Only on the Same Layer
- UPnP client (SDN’s miniupnpd) and IGD (modem) must be in the same broadcast domain. In double NAT setups, detection/negotiation often fails or is restricted.
#### Gussing ISPs Block UDP Ports
- Even if you configure UPnP, some ISPs filter inbound UDP traffic (including 1194).


## Failed in DMZ 

Tried DMZ on the Modem → Forwarding to SDN (Failed)

### What You Tried
- Enabled DMZ on the modem, pointing all inbound traffic to SDN’s WAN IP.

### Why It Still Failed
#### DMZ Only Works on the First NAT Layer
- DMZ forwards packets from the modem’s WAN to SDN. But if the modem’s WAN itself is behind CGNAT (100.64/10), the real public entry point is upstream at the ISP. CGNAT has no knowledge of your DMZ.
#### Conclusion
- With CGNAT, port forwarding/UPnP/DMZ cannot work.
- To use IPv4 inbound successfully, you’d need:
- A true public IPv4 from your ISP, or
- NAT-PMP/PCP support across CGNAT (rare), or
- A reverse tunnel via a VPS (FRP, WireGuard, ZeroTier).
- Otherwise, IPv4 inbound access is practically impossible.



## Finally success in IPv6

Its clean, end-to-end, NAT-free. With firewall open and DDNS set, OpenVPN works reliably.

The key benefit: IPv6 gives every device a globally routable address with no NAT. Once SDN obtained a public IPv6 prefix (240e:...) via PPPoE, inbound connectivity worked.

### Step-by-Step Guides

#### Let SDN Handle PPPoE
- Set Modem in bridge mode, let SDN does PPPoE.
- WAN/pppoe-wan receives:
IPv6: 240e:... GUA + delegated prefix (PD).
- P.S. If you dont have permission to change the connect mode of the Modem, then thats also something you need to figure out.

#### Enable IPv6 on LAN
- In SDN, set LAN interface to advertise IPv6 (RA + DHCPv6).

#### Open Firewall for IPv6
- LuCI → Network → Firewall → Rules:
- Add rule: allow UDP port 1194 on wan.

![Firewall for IPv6](img/phase2/allow-openvpn.png)


#### OpenVPN Server Config for IPv6
- almost same to phase I, but do need to have the following Push Setting
![Push Setting](img/phase2/pushsetting.png)


#### Having Static Routes in Multiple Subnets
- On SDN:
![SDN Static Route](img/phase2/sdnstaticroute.png)

- On Downstream Router (192.168.3.1):
![Downstream Router Static Route](img/phase2/downstreamrouterstaticroute.png)

#### Keep you can have latest IPv6 to connect to your SDN
- Have a Domain Name
- Install DDNS in SDN
- Monitor the IPv6 change and update the AAAA record in DNS provider accordingly
