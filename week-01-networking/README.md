# Week 1: Networking Fundamentals

## Goals
- Understand how networks move data
- Learn IPv4 addressing, private vs public IPs, and CIDR
- Run basic command-line network tests
- Practice subnet calculations by hand

## Completed
- Cisco NetAcad: first module on how networks work
- TryHackMe: "What is Networking"
- TryHackMe: "Linux Fundamentals 1"
- Videos on IP addresses
- Application submitted to Cloud Veterans
- Installed Cisco Packet Tracer on my personal laptop

## What I Learned

### IP addresses
An IP address identifies a device on a network. An IPv4 address has four octets, each from 0 to 255. The subnet mask or prefix length marks where the network portion ends and the host portion begins.

### Private IP ranges
| Range | CIDR |
|---|---|
| 10.0.0.0 to 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 to 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 to 192.168.255.255 | 192.168.0.0/16 |

### NAT
Network Address Translation lets devices with private IPs reach the internet. The router translates each private address to a public address, tracks the connections in a translation table, and uses port numbers (PAT) so many devices share one public IP.

## Command-Line Labs

### ping
- First attempt returned "Transmit failed. General failure."
- `ipconfig` showed "Media disconnected." The Ethernet cable was unplugged.
- After reconnecting, `ping 8.8.8.8` returned 4 sent, 4 received, 0 lost.
- Takeaway: check the physical connection first, then move up the stack.

### nslookup
- `nslookup google.com` returned a non-authoritative answer with IPv6 addresses.
- The local router handled the DNS request.

## CIDR Practice

| Address | Prefix | Host bits | Block size | Network | Usable range | Broadcast |
|---|---|---|---|---|---|---|
| 192.168.20.77 | /30 | 2 | 4 | 192.168.20.76 | .77 to .78 | .79 |
| 192.168.10.130 | /26 | 6 | 64 | 192.168.10.128 | .129 to .190 | .191 |
| 10.1.1.200 | /27 | 5 | 32 | 10.1.1.192 | .193 to .222 | .223 |
| 172.16.45.9 | /20 | 12 | 16 (third octet) | 172.16.32.0 | 172.16.32.1 to 172.16.47.254 | 172.16.47.255 |

My method: subtract the prefix from 32 to get host bits, calculate 2 to the power of the host bits for the block size, find the multiple at or just below the address, add the block size to find the next block, then step back one for the broadcast and two for the last usable host.


## Subnetting Explained: 172.20.100.5/22

32 minus 22 gives 10 host bits. The last octet takes 8 of them, which leaves 2 bits for the third octet. 2 to the power of 2 gives a block size of 4. The third octet counts in multiples of 4, and 100 is itself a multiple of 4, so the network address is 172.20.100.0. The first usable host sits one address up at 172.20.100.1. The next block starts at 172.20.104.0. One address before it, the last octet wraps around, so the broadcast address is 172.20.103.255 and the last usable host is 172.20.103.254.


## Weekly Log
- 12/18/26: Submitted application to Cloud Veterans

