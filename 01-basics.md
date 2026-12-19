# 01 — Nmap Basics

Before running scans, it helps to understand what Nmap is actually doing when it talks to a target — otherwise the commands in later sections are just syntax to memorize.

## What Nmap does

Nmap ("Network Mapper") sends specially crafted packets to a target and studies the responses to figure out:

- Which hosts on a network are alive
- Which ports on those hosts are open, closed, or filtered
- What service and version is running on an open port
- What operating system the host is likely running
- Whether known vulnerabilities might be present (via NSE scripts)

It does this without needing credentials or access to the target — everything is inferred from how the target's network stack responds (or doesn't respond) to probes.

## How a basic scan works (TCP)

TCP connections normally start with a **three-way handshake**:

1. Client sends `SYN` ("I'd like to connect")
2. Server replies `SYN-ACK` ("okay, go ahead") if the port is open
3. Client sends `ACK` to complete the connection

Nmap's default scan (`-sS`, the **SYN scan**) sends the `SYN` packet and looks only at the reply — it never completes the handshake. This makes it fast and, because no full connection is logged by many applications, relatively quiet. This is sometimes called a "half-open scan."

| Nmap sends | Target replies | Nmap concludes |
|---|---|---|
| SYN | SYN-ACK | Port is **open** |
| SYN | RST | Port is **closed** |
| SYN | *(nothing)* | Port is **filtered** (likely a firewall dropping packets) |

## The six port states Nmap reports

| State | Meaning |
|---|---|
| **open** | An application is actively accepting connections on this port |
| **closed** | Port is reachable but no application is listening |
| **filtered** | Nmap can't tell if the port is open — a firewall, filter, or other obstacle is blocking probes |
| **unfiltered** | Port is reachable but Nmap can't determine open/closed (seen with ACK scans) |
| **open\|filtered** | Nmap can't tell if open or filtered — no response received (common with UDP) |
| **closed\|filtered** | Nmap can't tell if closed or filtered |

most of what Nmap "finds" is really an inference based on the *absence* or *shape* of a response, not a direct answer from the target.

## Requires root/sudo for some scans

Scans that craft raw packets (like `-sS`) need raw socket access, so on Kali you'll typically run Nmap with `sudo`:

command:
sudo nmap -sS <target>

Scans that use the OS's normal connect() system call (like `-sT`) don't need elevated privileges, but are slower and more easily logged, since they complete the full TCP handshake.

---

**Next:** [02 — Host Discovery](./02-host-discovery.md)
