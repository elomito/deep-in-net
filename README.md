# deep-in-net

Hands-on introduction to networking with Cisco Packet Tracer (version 9.0.1, installed on Ubuntu). Each exercise has its own `.pkt` file in this repository, and this README documents the knowledge behind each one, the devices, the addressing, and how the networks were built and tested.

## Contents

- [Exercise 1: Direct PC-to-PC connections](#exercise-1-direct-pc-to-pc-connections)
- [Exercise 2: Switch and hub](#exercise-2-switch-and-hub)
- [Exercise 3: Servers on one network](#exercise-3-servers-on-one-network)
- [Exercise 4: A router between two networks](#exercise-4-a-router-between-two-networks)
- [Exercise 5: Two subnets joined by a router](#exercise-5-two-subnets-joined-by-a-router)
- [Exercise 6: Two routers and static routing](#exercise-6-two-routers-and-static-routing)
- [Exercise 7: Two routers, two LANs](#exercise-7-two-routers-two-lans)
- [Exercise 8: Three routers, three subnets](#exercise-8-three-routers-three-subnets)

---

## Exercise 1: Direct PC-to-PC connections

File: `ex01.pkt`

### Goal

Build three separate networks, each made of two PCs joined by a single cable, so that:

- PC0 can communicate with PC1
- PC2 can communicate with PC3
- PC4 can communicate with PC5

### Devices and cabling

| Pair | Devices | Port on each device | Cable used |
|---|---|---|---|
| 1 | PC0 and PC1 | FastEthernet0 (Fa0) | Copper crossover |
| 2 | PC2 and PC3 | FastEthernet0 (Fa0) | Copper crossover |
| 3 | PC4 and PC5 | FastEthernet0 (Fa0) | Copper crossover |

All six devices are generic PCs (PC-PT). Every pair joins two devices of the same type, which is why a crossover cable is required (see the knowledge section below). In Packet Tracer a crossover cable is drawn as a dashed line, and a working link shows a green triangle at both ends.

### Addressing plan

No default gateway or DNS server is configured on any PC, because each pair is a standalone network with no router and nothing outside it to reach.

| Device | IPv4 address | Subnet mask | Prefix |
|---|---|---|---|
| PC0 | 192.168.1.3 | 255.255.255.0 | /24 |
| PC1 | 192.168.1.4 | 255.255.255.0 | /24 |
| PC2 | 192.168.13.81 | 255.255.255.248 | /29 |
| PC3 | 192.168.13.82 | 255.255.255.248 | /29 |
| PC4 | 192.168.13.254 | 255.255.255.248 | /29 |
| PC5 | 192.168.13.253 | 255.255.255.248 | /29 |

The addresses given by the exercise are PC0 (192.168.1.3/24), PC3 (192.168.13.82/29) and PC4 (192.168.13.254/29). The addresses of PC1, PC2 and PC5 were chosen by me, and each one is a valid host address inside its own subnet, different from the address of its partner.

### Subnet calculations (done by hand)

#### How a mask splits an address

An IPv4 address is 32 bits, written as four numbers of 8 bits each. The prefix length (the number after the slash) says how many bits at the start are the **network** part. The remaining bits are the **host** part.

- All host bits set to 0 gives the **network address**.
- All host bits set to 1 gives the **broadcast address**.
- Both are reserved, so the number of usable hosts is 2 to the power of the host bits, minus 2.

Binary place values for one number: 128, 64, 32, 16, 8, 4, 2, 1.

#### Network 1: 192.168.1.0/24 (PC0 and PC1)

- Mask: 24 network bits, so 255.255.255.0. The first three numbers are the network, and only the last number is the host.
- Network address: 192.168.1.0
- Broadcast address: 192.168.1.255
- Usable range: 192.168.1.1 to 192.168.1.254
- Usable hosts: with 8 host bits there are 2 to the power of 8, which is 256, combinations. Subtracting the network address and the broadcast address leaves 254 usable hosts.

#### Network 2: 192.168.13.80/29 (PC2 and PC3)

- Mask: 29 network bits, which is 24 bits plus the first 5 bits of the last number. The last number of the mask is 11111000 = 128 + 64 + 32 + 16 + 8 = 248, so the mask is 255.255.255.248.
- Host bits: 3, so there are 2 to the power of 3 = 8 addresses per subnet, of which 6 are usable.
- Working on the last number of PC3's address, 82:
  - 82 in binary is 01010010 (64 + 16 + 2 = 82).
  - Split after the 5th bit: 01010 | 010.
  - Host bits to 000 gives 01010000 = 64 + 16 = 80. This is the network address.
  - Host bits to 111 gives 01010111 = 64 + 16 + 4 + 2 + 1 = 87. This is the broadcast address.
- Network address: 192.168.13.80
- Broadcast address: 192.168.13.87
- Usable range: 192.168.13.81 to 192.168.13.86
- Cross-check: subnets of a /29 start at multiples of 8 (80 is one, the next is 88), and each is 8 addresses long, so the block holding 82 runs from 80 to 87.

#### Network 3: 192.168.13.248/29 (PC4 and PC5)

- Working on the last number of PC4's address, 254:
  - 254 in binary is 11111110 (128 + 64 + 32 + 16 + 8 + 4 + 2 = 254).
  - Split after the 5th bit: 11111 | 110.
  - Host bits to 000 gives 11111000 = 248. This is the network address.
  - Host bits to 111 gives 11111111 = 255. This is the broadcast address.
- Network address: 192.168.13.248
- Broadcast address: 192.168.13.255
- Usable range: 192.168.13.249 to 192.168.13.254
- Note: 254 looks like an edge address, but it is the last usable host here, because the broadcast address is 255.
- Cross-check: the block of 8 that holds 254 starts at the multiple of 8 below it (248) and ends at 255.

### How the network was built

1. Placed six PCs in the Logical workspace and checked their names (PC0 to PC5).
2. Chose the **Copper Cross-Over** cable from the Connections category and joined Fa0 to Fa0 for each pair.
3. Waited for the link indicators to turn green at both ends of every cable.
4. On each PC, opened Desktop, then IP Configuration, selected Static, and entered the address and mask from the addressing plan, leaving the gateway and DNS empty.
5. Overwrote the mask on the .13.x PCs with 255.255.255.248, because Packet Tracer fills in 255.255.255.0 by default for a 192.x address.
6. Tested each pair (next section).
7. Saved the project as `ex01.pkt`.

### Testing

Each test runs in the PC's Command Prompt (Desktop tab):

- `ipconfig` shows the address and mask the PC is using, to confirm the values were typed correctly.
- `ping <address>` sends four ICMP echo requests and reports the replies.

| Test | Result |
|---|---|
| PC0 pings 192.168.1.4 (PC1) | 4 replies, 0% loss |
| PC2 pings 192.168.13.82 (PC3) | 4 replies, 0% loss |
| PC4 pings 192.168.13.253 (PC5) | 4 replies, 0% loss |

In Packet Tracer's Simulation mode, a Simple PDU was also sent for each pair, and the scenario table shows Successful for all three.

Observations from the ping output:

- The first reply is usually slower than the others. Before the first packet, the PC does not know the other PC's MAC address, so it first sends an ARP request to find it. After that the MAC address is remembered and the later replies take under 10 ms.
- TTL = 128 on the replies. That is the starting value used by these simulated PCs, and each router a packet crosses would reduce it by 1. It stays at 128 here because there is no router between the PCs.

### Troubleshooting note

At one point a ping showed 100% loss ("Request timed out" on every attempt). The cause was a typo in the target address: 196.168.13.82 was typed instead of 192.168.13.82. The PC compared the target's network part with its own, concluded it was on a different network, and, with no gateway to forward the packet, could not deliver it. Lesson: check the target address against the other PC's `ipconfig` output, and check layers in order (cable, addresses and masks, then ping).

### Knowledge

#### What is an RJ-45 cable?

An RJ-45 cable is a twisted-pair copper network cable with an 8-pin RJ-45 connector at each end. It contains 8 wires twisted into 4 pairs. Twisting makes outside electrical noise affect both wires of a pair equally, so the noise cancels out of the signal. It is the standard cable for Ethernet connections between PCs, switches, hubs and routers.

#### Which pins carry data

At 10 and 100 Mbps (FastEthernet), only two pairs are used:

- Pins 1 and 2: one pair, used for one direction
- Pins 3 and 6: another pair, used for the opposite direction

Pins 4, 5, 7 and 8 are unused at these speeds. Gigabit Ethernet uses all four pairs, but the same principle holds.

Devices come with one of two port wiring types:

| Port type | Devices | Sends on | Receives on |
|---|---|---|---|
| MDI | PCs, routers, servers | Pins 1 and 2 | Pins 3 and 6 |
| MDI-X | Switches, hubs | Pins 3 and 6 | Pins 1 and 2 |

#### Straight-through vs crossover

- **Straight-through cable:** each pin connects to the same-numbered pin at the other end (1 to 1, 2 to 2, 3 to 3, 6 to 6). Both ends use the same colour order (the same standard, normally T568B).
- **Crossover cable:** the transmit and receive pairs are swapped inside the cable (pin 1 to pin 3, pin 2 to pin 6, and the reverse). One end follows the T568A standard and the other end follows T568B.

Why the choice matters:

- A PC (MDI) and a switch (MDI-X) are opposites. The PC sends on pins 1 and 2 and the switch listens on pins 1 and 2, so a straight-through cable lines up each sender with a receiver.
- Two PCs are the same type. With a straight-through cable, PC0 would send on pins 1 and 2 and arrive at PC1's sending pins, and both would listen on pins 3 and 6 where nobody is sending. No link forms (the indicators stay red). A crossover cable swaps the pairs, so PC0's transmit pins reach PC1's receive pins and the other way round.

Rule of thumb:

| Connection | Cable |
|---|---|
| PC to switch, PC to hub, router to switch | Straight-through |
| PC to PC, switch to switch, hub to hub, router to router, PC to router | Crossover |

The rule follows the port type, not the device name, which is why PC to router also needs a crossover cable. Many modern devices have Auto-MDI/X and adapt to either cable, but Packet Tracer simulates the strict behaviour.

### Linux and Packet Tracer command comparison

The simulated PCs use a Windows-style command line, while the host machine runs Linux:

| Purpose | Packet Tracer PC | Linux |
|---|---|---|
| Show IP address and mask | `ipconfig` | `ip addr` (or `ip a`), or the older `ifconfig` from the net-tools package |
| Test reachability | `ping <address>` (stops after 4 attempts) | `ping <address>` (runs until Ctrl+C) |

---

## Exercise 2: Switch and hub

File: `ex02.pkt`

### Goal

Build two separate networks, one around a switch and one around a hub, each with five PCs. Every PC must be able to reach the other PCs on its own device.

### Devices and cabling

| Device | Type | Count |
|---|---|---|
| Switch | 2960-24TT | 1 |
| Hub | Hub-PT | 1 |
| S-PC1 to S-PC5 | PC-PT, connected to the switch | 5 |
| H-PC1 to H-PC5 | PC-PT, connected to the hub | 5 |

Cables: copper straight-through between each PC and the switch or the hub. Straight-through is used between unlike devices (PC to switch or hub). Crossover is for like devices (PC to PC, switch to switch).

### Addresses

| Device | IPv4 address | Subnet mask |
|---|---|---|
| S-PC1 to S-PC5 | 192.168.1.1 to 192.168.1.5 | 255.255.255.248 |
| H-PC1 to H-PC5 | 192.168.1.193 to 192.168.1.197 | 255.255.255.224 |

### Subnet calculations (done by hand)

#### Switch network (/29)

- Host bits: 32 - 29 = 3
- Last mask octet: 11111000 = 128 + 64 + 32 + 16 + 8 = 248, so the mask is 255.255.255.248
- Block size: 2^3 = 8, so the blocks are 0-7, 8-15, 16-23 and so on
- 192.168.1.5 falls in the 0-7 block: network 192.168.1.0, broadcast 192.168.1.7
- Usable range: 192.168.1.1 to 192.168.1.6, which is 6 hosts

#### Hub network (/27)

- Host bits: 32 - 27 = 5
- Last mask octet: 11100000 = 128 + 64 + 32 = 224, so the mask is 255.255.255.224
- Block size: 2^5 = 32, so the block starts are 0, 32, 64, 96, 128, 160, 192, 224
- 192.168.1.193 falls in the 192-223 block: network 192.168.1.192, broadcast 192.168.1.223
- Usable range: 192.168.1.193 to 192.168.1.222, which is 30 hosts

### Testing

All PCs on the switch ping each other, and all PCs on the hub ping each other. The four PDU pings from the exercise (S-PC2 to S-PC4, S-PC3 to S-PC1, H-PC2 to H-PC5, H-PC4 to H-PC2) all succeed.

### Knowledge: switch vs hub

- A hub works at OSI layer 1 (physical). It repeats every incoming signal out of all its other ports, so every device sees all traffic and they share one collision domain.
- A switch works at OSI layer 2 (data link). It learns which MAC address is on which port and forwards a frame only to the port of its destination, so each port is its own collision domain.

---

## Exercise 3: Servers on one network

File: `ex03.pkt`

### Goal

Set up four servers (HTTPS, FTP, DNS, DHCP) and six PCs on one network, so that the PCs get their addresses automatically, find the web server by name, and can use the FTP server.

### Network

One 2950 switch connects four servers and six PCs, all on the `192.168.1.0/24` network (subnet mask `255.255.255.0`).

| Device | Role | IP address |
|---|---|---|
| HTTPS SERVER | HTTPS only (HTTP disabled) | 192.168.1.99 (static) |
| FTP SERVER | FTP only | 192.168.1.100 (static) |
| DNS SERVER | DNS only | 192.168.1.101 (static) |
| DHCP SERVER | DHCP only | 192.168.1.1 (static) |
| PC0 to PC5 | Clients | 192.168.1.2 to 192.168.1.7 (DHCP) |

### Configuration

- **DHCP:** pool `serverPool` starts at 192.168.1.2 with 6 users, gateway 0.0.0.0, DNS server 192.168.1.101.
- **HTTPS:** HTTPS is on and HTTP is off. `index.html` displays a hello message.
- **FTP:** user `deepinnet` with RWDNL permissions (Read, Write, Delete, reName, List).
- **DNS:** an A record `deep-in-net.local` to 192.168.1.99, and a CNAME record `deep-in-net.com` to `deep-in-net.local`.

### Verification

- `https://deep-in-net.com` from PC1 shows "Hello Student" (`screenshots/ex03-https.png`).
- `http://deep-in-net.com` from PC1 is refused with "Server Reset Connection", so HTTP is disabled.
- PC2 logs in to `ftp 192.168.1.100` as `deepinnet` and `pwd` returns `/ftp` (`screenshots/ex03-ftp.png`).
- `ping deep-in-net.local` and `ping deep-in-net.com` from PC1 both resolve to 192.168.1.99 (`screenshots/ex03-dns.png`).
- PCs receive addresses from the DHCP server (`screenshots/ex03-dhcp.png`).

### Knowledge

**1. Define a server and its purpose in networking.**
A server is a computer that runs software that waits for requests and answers them. Its purpose is to provide a service to client devices. In this exercise the HTTPS server received the request `https://192.168.1.99` from a PC and returned the "Hello Student" page. Each server here provides only its own service.

**2. Explain DHCP and how it operates in a network.**
DHCP (Dynamic Host Configuration Protocol) automatically assigns network settings to devices such as PCs, which switch on and off and do not need a fixed address. It works in four steps called DORA. The PC sends a **Discover** because it has no address. The DHCP server replies with an **Offer** of an address. The PC sends a **Request** to accept that offer. The server sends an **Acknowledge** and leases the address for a set period. Addresses come from a pool and are not permanent, so a PC can get a different one after its lease ends. In this exercise the DHCP server (192.168.1.1) handed out addresses from 192.168.1.2 to 192.168.1.7, along with the subnet mask and the DNS server address 192.168.1.101.

**3. Define DNS and its role in network communication.**
DNS (Domain Name System) translates domain names that people can remember into the IP addresses that computers use to communicate. In this exercise the DNS server (192.168.1.101, a static address) holds two records: an **A record** mapping `deep-in-net.local` to 192.168.1.99, and a **CNAME record** mapping `deep-in-net.com` to `deep-in-net.local`. When PC1 typed `deep-in-net.com`, it asked the DNS server, whose address it had received from DHCP. The server followed the CNAME to the A record and answered 192.168.1.99, and PC1 then connected to the HTTPS server at that address.

**4. Understand the purpose of HTTP and how it is used in networking.**
HTTP (HyperText Transfer Protocol) is the set of rules a web browser and a web server use to communicate. The browser sends a **request** for a page and the server sends back a **response** containing it. HTTP sends everything as plain text, so anyone watching the network traffic could read it, including usernames and passwords. For that reason HTTP was disabled on the server in this exercise: when PC1 requested `http://deep-in-net.com`, the server refused with "Server Reset Connection".

**5. Explain HTTPS and how it is different from HTTP.**
HTTPS (HyperText Transfer Protocol Secure) works like HTTP, with the browser sending a request and the server sending a response, but it adds encryption. Before any data is sent, the browser and server perform a handshake using TLS (Transport Layer Security) to agree on a secret key. Everything exchanged afterwards is encrypted, so anyone watching the network traffic cannot read it, unlike HTTP, which sends plain text. The server also presents a certificate to prove its identity, so the browser knows it is not talking to an impostor. HTTP uses port 80 and HTTPS uses port 443. In this exercise `https://deep-in-net.com` loaded the "Hello Student" page, while `http://deep-in-net.com` was refused because HTTP was disabled on the server.

**6. Understand the purpose of FTP and how it operates in network communication.**
FTP (File Transfer Protocol) moves files between a client and a server, uploading and downloading them. The client connects and logs in with a username and password, and the server then allows only what that account's permissions permit. The `deepinnet` account was given RWDNL: Read, Write, Delete, reName and List. Typical commands are `dir` to list files, `get` to download, `put` to upload and `pwd` to show the current folder. FTP uses two connections, one for commands on port 21 and one for the file data. It sends everything in plain text, including the password, so secure alternatives such as FTPS and SFTP exist. In this exercise PC2 connected to the FTP server at 192.168.1.100, logged in as `deepinnet`, and `pwd` reported `/ftp` as the working directory.

**7. Define TCP and UDP communication and differentiate between them.**
TCP (Transmission Control Protocol) is connection-oriented: the two devices first set up a connection with a three-step handshake (SYN, SYN-ACK, ACK). It is reliable because every piece of data is acknowledged, anything lost is resent, and data arrives in order. This makes it slower, but suitable for web pages, file transfers and email. In this exercise HTTPS and FTP run over TCP. UDP (User Datagram Protocol) is connectionless: there is no handshake, the sender just sends, lost data is not resent and order is not guaranteed. This makes it faster and lighter, suitable for games, video calls, live streaming and short lookups. In this exercise DHCP and DNS lookups normally run over UDP. The key difference is that TCP trades speed for reliability, while UDP trades reliability for speed.

**8. Identify the OSI model layer where TCP and UDP operate.**
TCP and UDP operate at Layer 4, the Transport layer of the OSI model. This layer is responsible for delivering data between programs on different devices, using port numbers, either reliably (TCP) or quickly (UDP). In this exercise, PCs use UDP when they send requests to the DHCP and DNS servers, and TCP when the web browser communicates with the HTTPS server and when PC2 connects to the FTP server.

**9. Define a port in networking and its function.**
A port is a number that identifies a specific program or service on a device. An IP address delivers data to the right device, and the port delivers it to the right program on that device, like a building's street address and an apartment number. Port numbers range from 0 to 65535: 0 to 1023 are well-known ports reserved for standard services such as web and FTP, 1024 to 49151 are registered ports used by specific applications, and 49152 to 65535 are dynamic (ephemeral) ports picked temporarily by clients. An IP address combined with a port, such as `192.168.1.99:443`, is called a socket. In this exercise, when PC1 requested `https://deep-in-net.com`, it sent the request to port 443 on the HTTPS server at 192.168.1.99.

**10. Identify the port and OSI model layer for each protocol used.**

All five protocols are application-layer protocols (Layer 7). TCP and UDP, which carry them, operate at Layer 4, the Transport layer. HTTP was disabled on the HTTPS server, so only HTTPS was reachable.

| Protocol | Port(s) | Transport | OSI layer | Used in this exercise for |
|---|---|---|---|---|
| HTTP | 80 | TCP | 7 (Application) | Plain web pages (disabled on the server) |
| HTTPS | 443 | TCP | 7 (Application) | The "Hello Student" page |
| FTP | 21 (commands), plus a separate data connection | TCP | 7 (Application) | The `deepinnet` login from PC2 |
| DNS | 53 | UDP (TCP for very large answers) | 7 (Application) | Resolving `deep-in-net.com` to 192.168.1.99 |
| DHCP | 67 (server), 68 (client) | UDP | 7 (Application) | Assigning PCs addresses from .2 to .7 |

**11. Understand the different types of DNS records.**
A DNS record is one entry in a DNS server's list, made up of a name, a type and a value; the type says what kind of answer the value is. An **A record** maps a name to an IPv4 address, as `deep-in-net.local` to 192.168.1.99 did here. A **CNAME record** maps a name to another name (an alias), as `deep-in-net.com` to `deep-in-net.local` did here, so the lookup follows the alias and ends at the A record. Other types include **AAAA** (a name to an IPv6 address), **MX** (the mail server for a domain), **NS** (the name server responsible for a domain), **PTR** (an IP address back to a name, a reverse lookup), **TXT** (a piece of text, used for verification and email security) and **SOA** (administrative details about who is in charge of a domain's records).

---

## Exercise 4: A router between two networks

### Goal

Build a network in Cisco Packet Tracer where two PCs, each in a different network, communicate through a router. File: `ex04.pkt`.

### Devices

| Device | Type | Cable |
| --- | --- | --- |
| Router2 | Cisco 1841 router | Fa0/0 to PC0, Fa0/1 to PC1 |
| PC0 | PC-PT | Copper cross-over to Router2 Fa0/0 |
| PC1 | PC-PT | Copper cross-over to Router2 Fa0/1 |

A PC and a router use the same type of port, so they are joined with a copper cross-over cable.

### Addresses

Both networks use the mask 255.255.255.252 (/30).

| Device | Interface | IP address | Mask | Default gateway |
| --- | --- | --- | --- | --- |
| PC0 | FastEthernet0 | 192.168.1.2 | 255.255.255.252 | 192.168.1.1 |
| Router2 | Fa0/0 | 192.168.1.1 | 255.255.255.252 | not applicable |
| Router2 | Fa0/1 | 192.168.2.1 | 255.255.255.252 | not applicable |
| PC1 | FastEthernet0 | 192.168.2.2 | 255.255.255.252 | 192.168.2.1 |

### Subnet calculations (by hand)

Method: host bits = 32 minus the prefix length. Total addresses = 2 to the power of the host bits. Usable hosts = total minus 2. Then find which block of that size the address falls in.

For a /30:

- Host bits = 32 - 30 = 2
- Total addresses = 2 x 2 = 4
- Usable hosts = 4 - 2 = 2
- The blocks are .0 to .3, .4 to .7, .8 to .11, and so on.

PC0, 192.168.1.2/30: the number 2 falls in the block .0 to .3.

- Network address: 192.168.1.0
- Usable addresses: 192.168.1.1 and 192.168.1.2
- Broadcast address: 192.168.1.3

PC1, 192.168.2.2/30: the number 2 falls in the block .0 to .3.

- Network address: 192.168.2.0
- Usable addresses: 192.168.2.1 and 192.168.2.2
- Broadcast address: 192.168.2.3

Each network has only two usable addresses. Each PC takes .2, which leaves .1 for the router on that side.

### Steps

1. Added a Cisco 1841 router and renamed it Router2. Added two PC-PT devices and named them PC0 and PC1.
2. Connected PC0 to Router2 Fa0/0 and PC1 to Router2 Fa0/1 with copper cross-over cables.
3. Router interfaces start switched off, so I set Port Status to On for Fa0/0 and Fa0/1.
4. Gave Fa0/0 the address 192.168.1.1 and Fa0/1 the address 192.168.2.1, both with mask 255.255.255.252.
5. Set PC0 to a static address 192.168.1.2 with gateway 192.168.1.1, and PC1 to a static address 192.168.2.2 with gateway 192.168.2.1.
6. Checked each PC's settings with `ipconfig`.
7. Tested with ping, then with four simple PDUs in simulation mode.

### Tests

- PC0 to 192.168.1.1: 4 replies, TTL=255 (the reply came from the router).
- PC1 to 192.168.2.1: 4 replies, TTL=255.
- PC0 to 192.168.2.2: 4 replies, TTL=127. A PC starts at 128, so the packet lost one through the router.
- PC1 to 192.168.1.2: 4 replies, TTL=127.

PDU list, all successful ICMP:

| Source | Destination | Status |
| --- | --- | --- |
| PC0 | Router2 | Successful |
| PC1 | Router2 | Successful |
| PC0 | PC1 | Successful |
| PC1 | PC0 | Successful |

![Ex04 network](screenshots/ex04-network.png)

![Ex04 PDU list](screenshots/ex04-pdu-list.png)

### Knowledge

**What is a router and what is its role?**

A router is a hardware device that connects different networks and passes data between them. In Ex04, the two PCs are on different networks, 192.168.1.0/30 and 192.168.2.0/30. A device normally talks directly only to devices in its own network, so to reach another network it hands the packet to its default gateway, which is the router. The router has one address in each network (192.168.1.1 and 192.168.2.1), so it is a member of both. It reads the destination IP address of each packet and decides which port to send it out of.

**Differentiate between the switch and the router.**

A switch connects devices on the same network and moves data around inside that one network. A router connects different networks and moves data between them. A switch reads MAC addresses, learns which MAC address sits on which port, and sends data only to the port that needs it. A router reads the destination IP address and decides which network the packet should go to. In Ex02 the switch connected five PCs inside one network, 192.168.1.0/29. In Ex04 the router joined two networks, and the PCs could not reach each other without it.

**Identify the OSI model layer where a router operates.**

A router operates at Layer 3, the Network layer, because it reads IP addresses to decide where to send a packet. A switch reads MAC addresses and works at Layer 2, the Data Link layer.

**Understand the term "default gateway".**

The default gateway is the address a device sends a packet to when the destination is not in its own network. It is the router's address on the device's own side. PC0 (192.168.1.2/30) has the default gateway 192.168.1.1. When PC0 pings 192.168.2.2, it sees that the address is outside its own network, so it sends the packet to 192.168.1.1 and the router forwards it to PC1. The gateway must be inside the same network as the PC, which is why PC0 and PC1 use different gateways.

---

## Exercise 5: Two subnets joined by a router

### Goal

Build a network with one router (2911) and two switches (2960), with five PCs on each switch. Every device must be able to communicate with every other device, both on the same switch and across the router.

### Addressing plan

| Subnet | Network | Mask | Usable range | Router interface |
|---|---|---|---|---|
| 1 | 192.168.1.0/29 | 255.255.255.248 | .1 to .6 | Gig0/0 = 192.168.1.1 |
| 2 | 192.168.1.192/27 | 255.255.255.224 | .193 to .222 | Gig0/1 = 192.168.1.193 |

Network addresses were derived from the host addresses shown in the diagram (192.168.1.6/29 and 192.168.1.194/27):

- /29 has 3 host bits, so blocks of 8: the host .6 falls in the block 0 to 7.
- /27 has 5 host bits, so blocks of 32: the host .194 falls in the block 192 to 223.

| Device | IP address | Gateway |
|---|---|---|
| PC1 to PC5 | 192.168.1.2 to 192.168.1.6 | 192.168.1.1 |
| PC6 to PC10 | 192.168.1.194 to 192.168.1.198 | 192.168.1.193 |

### Configuration

Router0 (CLI):

    enable
    configure terminal
    interface gigabitEthernet 0/0
    ip address 192.168.1.1 255.255.255.248
    no shutdown
    exit
    interface gigabitEthernet 0/1
    ip address 192.168.1.193 255.255.255.224
    no shutdown
    end
    copy running-config startup-config

Each PC was set to a static IP address, mask and default gateway (Desktop, IP Configuration).

### How it works

- Devices on the same switch are in the same subnet, so they talk directly.
- A PC sending to the other subnet sends the packet to its default gateway (the router's address in its own subnet). The router forwards it out of the other interface.
- Router ports are shut down by default, so `no shutdown` is required.

### Verification

All four test packets succeeded: PC7 to PC9, PC5 to PC2, PC4 to PC9, PC10 to PC1.

![Ex05 network](screenshots/ex05-network.png)

![Ex05 PDU list](screenshots/ex05-pdu-list.png)

### Issues found

- PC4 initially had no default gateway (0.0.0.0), so its pings to the other subnet failed while pings on its own switch worked. Setting the gateway to 192.168.1.1 fixed it.
- The first cross-subnet ping can fail while ARP learns the hardware addresses. Re-sending it succeeds.

---

## Exercise 6: Two routers and static routing

### Goal

Connect two subnets through two routers joined by a serial link, so that the PC in subnet 1 and the PC in subnet 2 can ping each other in both directions.

### Devices

| Device | Type | Notes |
|---|---|---|
| Router1 | Router-PT | LAN side on FastEthernet0/0, link side on Serial2/0 (DCE end, clock rate 64000) |
| Router2 | Router-PT | LAN side on FastEthernet0/0, link side on Serial2/0 (DTE end) |
| PC1 | PC-PT | Subnet 1 |
| PC2 | PC-PT | Subnet 2 |

### Cables

- PC1 to Router1: copper cross-over (PC1 FastEthernet0 to Router1 FastEthernet0/0)
- PC2 to Router2: copper cross-over (PC2 FastEthernet0 to Router2 FastEthernet0/0)
- Router1 to Router2: serial DCE (Router1 Serial2/0 to Router2 Serial2/0)

### Addresses

| Device | Interface | IP address | Mask | Default gateway |
|---|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| Router1 | FastEthernet0/0 | 192.168.1.1 | 255.255.255.0 | n/a |
| Router1 | Serial2/0 | 10.10.0.1 | 255.255.255.252 | n/a |
| Router2 | Serial2/0 | 10.10.0.2 | 255.255.255.252 | n/a |
| Router2 | FastEthernet0/0 | 192.168.2.1 | 255.255.255.0 | n/a |
| PC2 | FastEthernet0 | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |

### Subnets

Method: host bits = 32 - prefix, total addresses = 2^host bits, then find which block the address falls in.

| Network | Prefix | Host bits | Total addresses | Network address | Usable range | Broadcast |
|---|---|---|---|---|---|---|
| Subnet 1 | /24 | 8 | 256 | 192.168.1.0 | 192.168.1.1 to 192.168.1.254 | 192.168.1.255 |
| Subnet 2 | /24 | 8 | 256 | 192.168.2.0 | 192.168.2.1 to 192.168.2.254 | 192.168.2.255 |
| Router link | /30 | 2 | 4 | 10.10.0.0 | 10.10.0.1 to 10.10.0.2 | 10.10.0.3 |

The /30 block has only two usable addresses, exactly enough for the two router ends of the link. The mask is 255.255.255.252 because the block size is 4 and 256 - 4 = 252 in the last octet.

### Steps

1. Placed two Router-PT routers and two PCs and named them Router1, Router2, PC1 and PC2.
2. Cabled the PCs to the routers with copper cross-over cables, and the routers to each other with a serial DCE cable (Router1 clicked first, so it is the DCE end).
3. Configured Router1 FastEthernet0/0 (192.168.1.1/24, port on) and PC1 (static address, gateway 192.168.1.1). Pinged the gateway from PC1: 4 of 4 replies.
4. Configured Router2 FastEthernet0/0 (192.168.2.1/24, port on) and PC2 (static address, gateway 192.168.2.1). Pinged the gateway from PC2: 4 of 4 replies.
5. Configured the serial link: Router1 Serial2/0 with clock rate 64000 and 10.10.0.1/30, Router2 Serial2/0 with 10.10.0.2/30, both ports on.
6. Tested PC1 to PC2 before adding routes: it failed with "Destination host unreachable" from Router1, because Router1 had no entry for 192.168.2.0.
7. Added a static route on each router:
   - Router1: network 192.168.2.0, mask 255.255.255.0, next hop 10.10.0.2
   - Router2: network 192.168.1.0, mask 255.255.255.0, next hop 10.10.0.1
8. Checked the routing tables with `show ip route` and saved the configuration with `write memory`.
9. PC1 to PC2 and PC2 to PC1 pings both succeeded.

### Routing tables

Router1:

- C 10.10.0.0/30 directly connected, Serial2/0
- C 192.168.1.0/24 directly connected, FastEthernet0/0
- S 192.168.2.0/24 [1/0] via 10.10.0.2

Router2:

- C 10.10.0.0/30 directly connected, Serial2/0
- S 192.168.1.0/24 [1/0] via 10.10.0.1
- C 192.168.2.0/24 directly connected, FastEthernet0/0

### Result

Both scenarios in the PDU list show Successful:

| Status | Source | Destination | Type |
|---|---|---|---|
| Successful | PC1 | PC2 | ICMP |
| Successful | PC2 | PC1 | ICMP |

![Network](screenshots/ex06-network.png)

![PDU list](screenshots/ex06-pdu-list.png)

![Router1 routing table](screenshots/ex06-routing-table.png)

### Knowledge

**What is a routing table and explain its role in routing network traffic?**

A routing table is a list of network and mask addresses that helps a router discern which ports it should send received packets to. Each entry says which network the router knows about and where to send packets for it: either out of one of its own interfaces, or to the next-hop address of a neighbouring router.

When a packet arrives, the router reads its destination IP address and checks which network in the table the address falls inside, using the mask of each entry. If it finds a match, it forwards the packet out of the interface, or to the next hop, listed for that network. If no entry matches and there is no default route, the router drops the packet and sends back "Destination host unreachable". This is what happened in Ex06 before the static routes were added: Router1 had no entry for 192.168.2.0, so it refused the ping from PC1.

Entries get into the table in two ways:

- A **C** (connected) line appears automatically when an interface has an IP address and is switched on. The router knows that network directly because it is attached to it. In Ex06, Router1 has C lines for 192.168.1.0/24 and 10.10.0.0/30.
- An **S** (static) line appears when an administrator adds it by hand with the `ip route` command, giving the destination network, its mask and the next-hop address. In Ex06, Router1 has the S line for 192.168.2.0/24 via 10.10.0.2. The `[1/0]` shows an administrative distance of 1 and a metric of 0, which are the defaults for a static route.

Both routers needed a route because a ping travels in both directions. When PC1 pings PC2, the request reaches PC2 only if Router1 knows how to reach 192.168.2.0. The reply then has to travel back to PC1 in 192.168.1.0, so Router2 must know how to reach that network too. With a route on only one router, the request arrives but the reply is lost, and the ping fails.

---

## Exercise 7: Two routers, two LANs

### Goal

Connect two LANs through two routers joined by a serial link, so that:

- devices on the same switch can talk to each other,
- every device in subnet 1 can reach every device in subnet 2, and the other way round.

File: `ex07.pkt`

### Devices

- 2 routers (Router-PT): Router1, Router2, each with a serial module
- 2 switches (2960): Switch1, Switch2
- Subnet 1 side: PC1, PC2, PC3, PC4, PC5
- Subnet 2 side: Laptop0, PC6, PC7, PC8
- 1 serial DCE cable between the routers, straight-through copper cables everywhere else

### Subnets and how they were worked out

Method: host bits = 32 - prefix, total addresses = 2^host bits, then find the block the address falls in.

| Network | Prefix | Host bits | Total | Block | Usable |
|---|---|---|---|---|---|
| Subnet 1 (Switch1 LAN) | 192.168.1.0/24 | 8 | 256 | 192.168.1.0 - 192.168.1.255 | .1 - .254 |
| Subnet 2 (Switch2 LAN) | 192.168.2.0/24 | 8 | 256 | 192.168.2.0 - 192.168.2.255 | .1 - .254 |
| Router link | 10.10.0.0/30 | 2 | 4 | 10.10.0.0 - 10.10.0.3 | .1 and .2 |

### Addresses

| Device | Port | Address | Mask | Gateway |
|---|---|---|---|---|
| Router1 | Fa0/0 | 192.168.1.1 | 255.255.255.0 | |
| Router1 | Se2/0 (DCE, clock rate 64000) | 10.10.0.1 | 255.255.255.252 | |
| Router2 | Se2/0 | 10.10.0.2 | 255.255.255.252 | |
| Router2 | Fa0/0 | 192.168.2.1 | 255.255.255.0 | |
| PC1 - PC5 | | 192.168.1.2 - 192.168.1.6 | 255.255.255.0 | 192.168.1.1 |
| Laptop0, PC6, PC7, PC8 | | 192.168.2.2 - 192.168.2.5 | 255.255.255.0 | 192.168.2.1 |

### Steps

1. Placed the routers, switches and end devices and cabled them. Added a serial module to each router (power off, insert, power on).
2. Gave each router LAN port its address and turned it on with `no shutdown`.
3. Gave each serial port its address. Set `clock rate 64000` on Router1 only, because its end of the cable is the DCE end (marked with the clock icon).
4. Added a static route on each router:
   - Router1: `ip route 192.168.2.0 255.255.255.0 10.10.0.2`
   - Router2: `ip route 192.168.1.0 255.255.255.0 10.10.0.1`
5. Set a static address, mask and default gateway on every PC and the laptop.
6. Tested with ping and with the four PDUs from the exercise.

### Why these things were needed

- **Clock rate:** a serial link is synchronous, so both ends must agree on exactly when each bit starts and ends. The DCE end of the cable supplies that timing signal (the clock) and sets the speed, and the DTE end follows it. If the DCE end has no `clock rate`, there is no clock signal and the link does not come up: the interface can show the line as up while the line protocol stays down. That is why `clock rate 64000` is set on Router1, the DCE end, and not on Router2.
- **Default gateway on each PC:** a PC only sends directly to addresses inside its own subnet. For any other address it sends the packet to its default gateway, which is the router's address on its own LAN. Without a gateway the PC has nowhere to send traffic for another subnet, so pings on the same switch work while pings to the other subnet fail.
- **Static routes:** by default a router only knows the networks it is directly connected to (the `C` lines in the routing table). Router1 does not know that 192.168.2.0/24 exists, and Router2 does not know about 192.168.1.0/24. A static route adds that missing knowledge: it tells the router that to reach a given network it must send the packet to the next-hop address of the neighbouring router. Both routers need one, so that the request goes there and the reply comes back.

### Results

- Same switch: PC1 to PC2 succeeds.
- Across the routers: PC1 to Laptop0 and PC1 to PC8 succeed (TTL 126 = 128 minus two routers).
- Exercise PDU list: PC4 to PC1, Laptop0 to PC8, PC3 to Laptop0, PC7 to PC1 are all Successful.

![Ex07 network](screenshots/ex07-network.png)

![Ex07 PDU list](screenshots/ex07-pdu-list.png)

---

## Exercise 8: Three routers, three subnets

### Goal

Build a network of three routers in a chain (Router1 - Router2 - Router3). Each router has its own LAN behind a switch, and the routers are joined by two serial links. Every device on the same switch must reach each other, and every subnet must reach every other subnet.

File: `ex08.pkt`

### Devices

| Device | Count | Role |
|---|---|---|
| Router-PT | 3 | Router1 (subnet 1), Router2 (subnet 2, middle), Router3 (subnet 3) |
| 2960 switch | 3 | Switch1, Switch2, Switch3, one per subnet |
| PC-PT | 10 | PC1-PC5 (subnet 1), PC6-PC8 (subnet 2), PC9-PC11 (subnet 3) |
| Laptop-PT | 1 | Laptop1 (subnet 2) |

Cables: copper straight-through for PC/laptop to switch and switch to router, serial DCE for the two router-to-router links.

### Subnet calculations

Method used for every subnet: host bits = 32 - prefix, total addresses = 2^host bits, then find which block the address falls in.

| Subnet | Prefix | Host bits | Total addresses | Block of the given address | Network | Usable range | Broadcast |
|---|---|---|---|---|---|---|---|
| Subnet 1 (Switch1) | /26 (255.255.255.192) | 6 | 64 | 166 is in 128-191 | 192.168.1.128 | 192.168.1.129 - 192.168.1.190 (62 hosts) | 192.168.1.191 |
| Subnet 2 (Switch2) | /24 (255.255.255.0) | 8 | 256 | whole 192.168.2.x | 192.168.2.0 | 192.168.2.1 - 192.168.2.254 (254 hosts) | 192.168.2.255 |
| Subnet 3 (Switch3) | /28 (255.255.255.240) | 4 | 16 | 164 is in 160-175 | 192.168.3.160 | 192.168.3.161 - 192.168.3.174 (14 hosts) | 192.168.3.175 |
| Link Router1-Router2 | /30 (255.255.255.252) | 2 | 4 | 10.10.0.0-3 | 10.10.0.0 | 10.10.0.1 - 10.10.0.2 (2 hosts) | 10.10.0.3 |
| Link Router2-Router3 | /30 (255.255.255.252) | 2 | 4 | 10.10.1.0-3 | 10.10.1.0 | 10.10.1.1 - 10.10.1.2 (2 hosts) | 10.10.1.3 |

Each router takes the first usable address of its LAN as the gateway for that subnet.

### Addressing

**Routers**

| Router | Interface | IP address | Mask | Connected to |
|---|---|---|---|---|
| Router1 | Fa0/0 | 192.168.1.129 | 255.255.255.192 | Switch1 (Fa0/6) |
| Router1 | Se2/0 (DCE, clock rate 64000) | 10.10.0.1 | 255.255.255.252 | Router2 Se2/0 |
| Router2 | Fa0/0 | 192.168.2.1 | 255.255.255.0 | Switch2 |
| Router2 | Se2/0 | 10.10.0.2 | 255.255.255.252 | Router1 Se2/0 |
| Router2 | Se3/0 (DCE, clock rate 64000) | 10.10.1.1 | 255.255.255.252 | Router3 Se2/0 |
| Router3 | Fa0/0 | 192.168.3.161 | 255.255.255.240 | Switch3 |
| Router3 | Se2/0 | 10.10.1.2 | 255.255.255.252 | Router2 Se3/0 |

**Hosts**

| Device | IP address | Mask | Default gateway |
|---|---|---|---|
| PC1 | 192.168.1.130 | 255.255.255.192 | 192.168.1.129 |
| PC2 | 192.168.1.131 | 255.255.255.192 | 192.168.1.129 |
| PC3 | 192.168.1.132 | 255.255.255.192 | 192.168.1.129 |
| PC4 | 192.168.1.133 | 255.255.255.192 | 192.168.1.129 |
| PC5 | 192.168.1.166 | 255.255.255.192 | 192.168.1.129 |
| Laptop1 | 192.168.2.2 | 255.255.255.0 | 192.168.2.1 |
| PC6 | 192.168.2.3 | 255.255.255.0 | 192.168.2.1 |
| PC7 | 192.168.2.4 | 255.255.255.0 | 192.168.2.1 |
| PC8 | 192.168.2.5 | 255.255.255.0 | 192.168.2.1 |
| PC10 | 192.168.3.162 | 255.255.255.240 | 192.168.3.161 |
| PC11 | 192.168.3.163 | 255.255.255.240 | 192.168.3.161 |
| PC9 | 192.168.3.164 | 255.255.255.240 | 192.168.3.161 |

### Routing

Each router only knows the networks it is directly connected to, so static routes were added for every other network. The format is `ip route <destination network> <mask> <next hop>`, where the next hop is the neighbouring router's address on the shared link.

| Router | Destination network | Mask | Next hop |
|---|---|---|---|
| Router1 | 192.168.2.0 | 255.255.255.0 | 10.10.0.2 |
| Router1 | 10.10.1.0 | 255.255.255.252 | 10.10.0.2 |
| Router1 | 192.168.3.160 | 255.255.255.240 | 10.10.0.2 |
| Router2 | 192.168.1.128 | 255.255.255.192 | 10.10.0.1 |
| Router2 | 192.168.3.160 | 255.255.255.240 | 10.10.1.2 |
| Router3 | 192.168.2.0 | 255.255.255.0 | 10.10.1.1 |
| Router3 | 10.10.0.0 | 255.255.255.252 | 10.10.1.1 |
| Router3 | 192.168.1.128 | 255.255.255.192 | 10.10.1.1 |

Router2 sits in the middle, so it needs one route in each direction. Router1 and Router3 are at the ends, so they send everything beyond their LAN through Router2.

### Steps

1. Placed the three routers, three switches, PCs and the laptop, then cabled the LANs with copper straight-through cables and the two router links with serial DCE cables.
2. Worked out the five subnets by hand (table above).
3. Configured each router's LAN interface with its gateway address and turned it on with `no shutdown`.
4. Configured the serial interfaces on both links, with `clock rate 64000` on the DCE side of each.
5. Set a static IP, mask and default gateway on every PC and the laptop.
6. Added the static routes (table above) and checked them with `show ip route`.
7. Tested with pings and with the PDU list.

### Verification

Routing tables checked with `show ip route`: Router1 shows 3 static routes, Router2 shows 2, Router3 shows 3, plus the connected (`C`) networks.

Pings between subnets (TTL shows how many routers were crossed, starting from 128):

| Test | Result | TTL | Routers crossed |
|---|---|---|---|
| PC1 to PC6 (subnet 1 to 2) | Successful | 126 | 2 |
| PC1 to PC9 (subnet 1 to 3) | Successful | 125 | 3 |
| PC6 to PC1 (subnet 2 to 1) | Successful | 126 | 2 |
| PC6 to PC9 (subnet 2 to 3) | Successful | 126 | 2 |
| PC9 to PC1 (subnet 3 to 1) | Successful | 125 | 3 |
| PC9 to PC6 (subnet 3 to 2) | Successful | 126 | 2 |

Devices on the same switch also reply to each other in all three subnets.

Note: in the PDU list, the first packet of a new test can show `Failed` while the devices learn each other's MAC addresses (ARP). Firing the same test again shows `Successful`.

### Screenshots

![Ex08 network](screenshots/ex08-network.png)

![Ex08 PDU list](screenshots/ex08-pdu-list.png)
