# Building a Secure and Extendable Networking Layer for My Home AI Lab

## Introduction

As part of my home AI lab project, I designed and implemented a secure and functional networking infrastructure to support all backend server operations and remote access. One of the most critical components was enabling safe and encrypted access through OpenVPN, so I can manage my lab from anywhere. In this blog, I’ll walk you through how I built this networking setup step by step, with real topology diagrams and tested configurations.

## Current Network Architecture - Completed 

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/current-network.png]]


---

## Key Elements:

- **SDN** : I am using NanoPi with OpenWRT
- **OpenVPN Server**: Installed on SDN
- **OpenVPN Client**: OpenVPN client installed on my laptop to establish remote connections. While it’s currently operating within the same local network as first stage, the upcoming phase, will enable secure internet-based access from external networks.



## Prepare Certificates

### DH Parameter bits

```openssl dhparam -out dh3072.pem 3072```

### CA, Server and Client Certificates

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/CA&Leaf-chain.png]]


#### Certificate Authority (CA)

The root entity that issues and signs all other certificates (both server and client). CA-1 in my screenshot is the CA that signed both the server and client certificates.

I am leveraging ed25519 when generate Private key as it provides 128 bits of security, comparable to a 3072-bit RSA key, its far more efficient.

#### Server and Client Certificates

- **OpenVPNServer-R5S-1** is used for Identifying the server during connection. The server uses this certificate and its corresponding private key to prove its identity to clients. It signed by CA, which means clients will trust this server as long as they also trust the CA.

- **OpenVPNClient-MBPM3-1** is used for Identifying the client device (in your case, a MacBook Pro). also Signed by same CA, so the server knows it can trust the connecting client.



## SDN Configuration


### Install OpenVPN

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/installOpenVPN.png]]

### Create an Instance

Create an Instance based on template `Server configuration for a routed multi-client VPN`

#### Config Network

Select tcp-server

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/network-1.png]]


#### Config VPN

In the default configuration, OpenVPN does not forward traffic beyond the VPN subnet. Enable Push to ensure that any connected VPN client will automatically receive the correct routing instructions to access internal resources like iDRAC interfaces or admin services.

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/network-1.png]]


#### Upload Certificate

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/network-3.png]]


#### Enable and Start the Instance

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/network-4.png]]

Checking system log to make sure its up and running

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/network-5.png]]


## Firewall Configuration

Key Points When Configuring Firewall
- **LAN ↔ Tunnel** Device Communication (Passive Reachability)
	•	If you want LAN devices to reach VPN clients without additional routing configuration:
	•	Ensure tun0 and LAN interfaces are assigned to the same zone
- **Tunnel ↔ LAN** Communication (VPN Client Access to Local Devices)
	•	If you want VPN clients to access local network devices:
	•	The firewall must allow forwarding from the tun zone to the LAN or to unspecified zones

By default, devices connected via the OpenVPN tunnel (tun0) may not be allowed to directly reach each other, depending on your system’s firewall or zone configuration. To enable direct communication between VPN clients, make sure to assign the tun device to a permissive firewall zone or explicitly allow traffic within the VPN subnet:

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/fw-1.png]]

And alos need to configure Allow-OpenVPN-Inbound Traffic Rules

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/fw-2.png]]



## Client Configuration


On my Mac, I am using this one - https://openvpn.net/client/

What you need to do is preparing the `ovpn` format file


```
# Use AES-256-CBC cipher for data channel encryption (256-bit key in CBC mode)
cipher AES-256-CBC
# Declare this is a client configuration
client
# Set timeout (in seconds) for server polling attempts
server-poll-timeout 4
# Do not bind to a specific local port (useful behind NAT or with multiple clients)
nobind
# First remote server to connect to (TCP protocol on port 1194)
remote HOSTNAME 1194 tcp
# Second remote server to try (UDP protocol on port 1194)
remote HOSTNAME 1194 udp
# Use a TUN interface for routed IP-level VPN (Layer 3)
dev tun
# Explicitly specify the device type as TUN
dev-type tun
# Require the remote certificate to be of type "server"
remote-cert-tls server
# Enforce minimum TLS version 1.2 for secure connections
tls-version-min 1.2
# Set the TLS session renegotiation interval to 604800 seconds (7 days)
reneg-sec 604800
# Set the verbosity level of log output (3 = moderate detail)
verb 3
# Send client metadata (OS, version, etc.) to server
push-peer-info
# Enable LZO compression (⚠️ deprecated; avoid unless absolutely needed)
comp-lzo yes

<ca>
-----BEGIN CERTIFICATE-----
CA CERTIFICATE
-----END CERTIFICATE-----
</ca>
<cert>
-----BEGIN CERTIFICATE-----
Client CERTIFICATE
-----END CERTIFICATE-----
</cert>
<key>
-----BEGIN RSA PRIVATE KEY-----
Client PRIVATE KEY
-----END RSA PRIVATE KEY-----
</key>

```

### Improt Profile to OpenVPN client

Once you establish the connection successfully, you will assign a new `Private IP`


[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/OpenVPN.png]]



## Testing

Using docker to set up a static web site on my Mac. 

`docker run --rm -p 8888:80 nginxdemos/hello`

Then from other devices within same local network can visit the demo site

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/website-1.png]]

[[https://github.com/VampireDaniel/HomeLab/blob/main/Networking/img/website-2.png]]


## In next phase


I will configure my laptop to establish secure remote connections from external networks, allowing remote management of the AI lab over the internet.