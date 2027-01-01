# Week 1: Networking

## What I Learned This Week
- Completed the first Cisco NetAcad module on how networks work.
- Completed the TryHackMe rooms "What is Networking" and "Linux Fundamentals 1."
- Watched videos on IP addresses and wrote my own summaries of the network and host portions of an address.
- Installed Cisco Packet Tracer on my personal laptop and built two labs.
- Submitted an application to Cloud Veterans.

## IP Address Concepts
An IPv4 address has 32 bits, written as four octets. The subnet mask or CIDR prefix splits the address into a network portion and a host portion. Devices with the same network portion share a network and reach each other directly. Devices with different network portions need a router to pass traffic between them.

## Private Ranges
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

Home and office networks use these ranges internally.

## NAT
Network Address Translation lets many devices on a private network share one public IP address. The router rewrites the source address of outgoing traffic and tracks each connection, so replies reach the right device.

## Ping and DNS Labs
**Ping troubleshooting.** My first ping returned "Transmit failed. General failure." Running `ipconfig` showed "Media disconnected," and I found the Ethernet cable unplugged. After I plugged it in, `ping 8.8.8.8` returned 4 sent, 4 received, 0 lost.

**DNS lookup.** `nslookup google.com` returned a non-authoritative answer with IPv6 addresses. My home gateway handled the DNS request.

**Lesson.** Check the physical connection first, then move up through IP settings, ping, and DNS.

## Subnetting Method
1. Host bits = 32 minus the prefix.
2. Subtract 8 for each full octet the host bits cover. The remainder sits in the interesting octet.
3. Block size = 2 to the power of the remaining bits.
4. List the multiples of the block size and find the block that holds the address. That multiple is the network address.
5. Next network = block start plus block size.
6. Broadcast = one address below the next network.
7. First host = network plus 1. Last host = broadcast minus 1.
8. Usable hosts = 2 to the power of the host bits, minus 2.

## CIDR Table
| Prefix | Subnet Mask | Host Bits | Block Size | Usable Hosts |
|--------|-------------|-----------|------------|--------------|
| /18 | 255.255.192.0 | 14 | 64 (3rd octet) | 16,382 |
| /19 | 255.255.224.0 | 13 | 32 (3rd octet) | 8,190 |
| /20 | 255.255.240.0 | 12 | 16 (3rd octet) | 4,094 |
| /21 | 255.255.248.0 | 11 | 8 (3rd octet) | 2,046 |
| /22 | 255.255.252.0 | 10 | 4 (3rd octet) | 1,022 |
| /23 | 255.255.254.0 | 9 | 2 (3rd octet) | 510 |
| /26 | 255.255.255.192 | 6 | 64 (4th octet) | 62 |
| /27 | 255.255.255.224 | 5 | 32 (4th octet) | 30 |
| /28 | 255.255.255.240 | 4 | 16 (4th octet) | 14 |
| /29 | 255.255.255.248 | 3 | 8 (4th octet) | 6 |
| /30 | 255.255.255.252 | 2 | 4 (4th octet) | 2 |

## Subnetting Write-Ups

### 10.50.130.77/18
32 minus 18 gives 14 host bits. The last octet takes 8 of them, which leaves 6 bits for the third octet. 2 to the power of 6 gives a block size of 64. The third octet counts in multiples of 64, and 130 falls in the block that starts at 128 (covering 128 through 191). The network address is 10.50.128.0. The next block starts at 10.50.192.0, so the broadcast address is 10.50.191.255. The usable range runs from 10.50.128.1 to 10.50.191.254, which holds 16,382 hosts (2 to the power of 14, minus 2).

### 10.200.150.33/19
32 minus 19 gives 13 host bits. The last octet takes 8 of them, which leaves 5 bits for the third octet. 2 to the power of 5 gives a block size of 32. The third octet counts in multiples of 32, and 150 falls in the block that starts at 128 (covering 128 through 159). The network address is 10.200.128.0. The next block starts at 10.200.160.0, so the broadcast address is 10.200.159.255. The usable range runs from 10.200.128.1 to 10.200.159.254, which holds 8,190 hosts (2 to the power of 13, minus 2).

### 172.16.45.9/20
32 minus 20 gives 12 host bits. The last octet takes 8 of them, which leaves 4 bits for the third octet. 2 to the power of 4 gives a block size of 16. The third octet counts in multiples of 16, and 45 falls in the block that starts at 32 (covering 32 through 47). The network address is 172.16.32.0. The next block starts at 172.16.48.0, so the broadcast address is 172.16.47.255. The usable range runs from 172.16.32.1 to 172.16.47.254, which holds 4,094 hosts (2 to the power of 12, minus 2).

### 172.18.77.9/21
32 minus 21 gives 11 host bits. The last octet takes 8 of them, which leaves 3 bits for the third octet. 2 to the power of 3 gives a block size of 8. The third octet counts in multiples of 8, and 77 falls in the block that starts at 72 (covering 72 through 79). The network address is 172.18.72.0. The next block starts at 172.18.80.0, so the broadcast address is 172.18.79.255. The usable range runs from 172.18.72.1 to 172.18.79.254, which holds 2,046 hosts (2 to the power of 11, minus 2).

### 172.20.100.5/22
32 minus 22 gives 10 host bits. The last octet takes 8 of them, which leaves 2 bits for the third octet. 2 to the power of 2 gives a block size of 4. The third octet counts in multiples of 4, and 100 falls in the block that starts at 100 (covering 100 through 103). The network address is 172.20.100.0. The next block starts at 172.20.104.0, so the broadcast address is 172.20.103.255. The usable range runs from 172.20.100.1 to 172.20.103.254, which holds 1,022 hosts (2 to the power of 10, minus 2).

### 192.168.99.200/23
32 minus 23 gives 9 host bits. The last octet takes 8 of them, which leaves 1 bit for the third octet. 2 to the power of 1 gives a block size of 2. The third octet counts in multiples of 2, and 99 falls in the block that starts at 98 (covering 98 and 99). The network address is 192.168.98.0. The next block starts at 192.168.100.0, so the broadcast address is 192.168.99.255. The usable range runs from 192.168.98.1 to 192.168.99.254, which holds 510 hosts (2 to the power of 9, minus 2).

### Small Blocks
- `192.168.20.77/30`: block 4, network `.76`, usable `.77` to `.78`, broadcast `.79`.
- `192.168.10.130/26`: block 64, network `.128`, usable `.129` to `.190`, broadcast `.191`.
- `10.1.1.200/27`: block 32, network `.192`, usable `.193` to `.222`, broadcast `.223`.
- `192.168.20.200/28`: block 16, network `.192`, usable `.193` to `.206`, broadcast `.207`.
- `192.168.20.77/28`: network `.64`, usable `.65` to `.78`, broadcast `.79`.
- `192.168.20.77/29`: network `.72`, usable `.73` to `.78`, broadcast `.79`.

## Packet Tracer Labs

### Lab 1: Same Subnet
I connected two PCs through a switch and gave each a static IP address on the same network.

| Device | IP Address | Subnet Mask |
|--------|------------|-------------|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.11 | 255.255.255.0 |

Result: ping from PC0 to PC1 returned 4 sent, 4 received, 0 lost.

[View the full-size screenshot](screenshots/week1-lab1.png)

### Lab 2: Different Subnets
I changed PC0 to `192.168.20.10/24` and left PC1 at `192.168.10.11/24`.

Prediction: the ping would fail, because the network portions differ.

Result: "Request timed out" appeared four times, with 4 sent, 0 received, and 4 lost (100% loss).

Explanation: the two PCs sit on different networks, and a switch only forwards traffic within one network. A router with a default gateway on each network routes traffic between them.

## Next Up: Week 2
- Add a router to the Packet Tracer topology.
- Configure a default gateway on each PC.
- Connect `192.168.10.0/24` and `192.168.20.0/24` and ping across the router.
