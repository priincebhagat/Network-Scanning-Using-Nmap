# 02 — Host Discovery

Before scanning ports, you first need to know which hosts on the network are actually alive. In a real engagement you often don't start with a specific target IP — you sweep a whole subnet to find out what's reachable, then pick targets from there.

**Lab setup for this section:**
- Kali Linux (attacker): `192.168.170.128`
- Metasploitable 2 (target): `192.168.170.129`
- Both on the same VMware host-only network (`192.168.170.0/24`)

---

## Step 1: Confirm basic connectivity (ping)

Before touching Nmap, a plain `ping` confirms the two VMs can reach each other at the network layer.

**Command:**
```bash
ping 192.168.170.129
```

**Output:**

![Ping output showing 0% packet loss between Kali and Metasploitable](./screenshots/ping-output.png)

30 packets transmitted, 30 received, 0% packet loss, round-trip min/avg/max/mdev = 0.331/5.312/66.716/13.759 ms

**Interpretation:**
0% packet loss confirms Kali and Metasploitable can reach each other with no network-layer obstruction — they're correctly placed on the same virtual subnet. This is a prerequisite check: if ping fails, no Nmap scan will succeed either, since both rely on the same underlying routing.

**Why this one:** A quick sanity check before running Nmap — it isolates "is the network set up correctly" from "is Nmap working correctly," so you know where to troubleshoot if something fails later.

---

## Step 2: Sweep the subnet with Nmap (`-sn`)

The `-sn` flag tells Nmap to skip port scanning entirely and just determine which hosts respond — this is Nmap's dedicated host discovery mode (sometimes still called a "ping scan," though it uses more than just ICMP under the hood).

**Command:**
```bash
sudo nmap -sn 192.168.170.0/24
```

Note the `/24` — this isn't a single IP, it's CIDR notation telling Nmap to sweep the entire subnet (every address from `.1` to `.254`), not just one host. `sudo` is required because raw socket access is needed to craft the discovery probes; without it, Nmap fails with "Operation not permitted."

**Output:**

![Nmap host discovery scan showing 4 hosts up on the subnet](./screenshots/nmap-sn-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-19 20:52 -0500
Nmap scan report for 192.168.170.1
Host is up (0.00078s latency).
MAC Address: 00:50:56:C0:00:01 (VMware)
Nmap scan report for 192.168.170.129
Host is up (0.0029s latency).
MAC Address: 00:0C:29:6A:31:0D (VMware)
Nmap scan report for 192.168.170.254
Host is up (0.00054s latency).
MAC Address: 00:50:56:F7:1D:1C (VMware)
Nmap scan report for 192.168.170.128
Host is up.
Nmap done: 256 IP addresses (4 hosts up) scanned in 10.92 seconds
```

**Interpretation:**
The sweep found **4 live hosts**, not just the 2 I expected:

| IP | Likely identity |
|---|---|
| `192.168.170.1` | VMware host-only network gateway (the physical host adapter) |
| `192.168.170.128` | Kali Linux (attacker, this machine) |
| `192.168.170.129` | Metasploitable 2 (target) |
| `192.168.170.254` | VMware's virtual DHCP server |

This is a useful finding in its own right: a `/24` sweep reveals *everything* alive on the subnet, including infrastructure you didn't deliberately place there (the VMware gateway and DHCP server). In a real-world engagement, this is exactly the behavior that makes host discovery valuable as a first step — it surfaces targets you didn't know to look for, before you commit to scanning any single one in depth.

All four hosts resolved almost instantly (sub-3ms latency), confirming this is a local virtual network with no routing overhead.

**Why this one:** `-sn` is much faster and quieter than running a full port scan against every possible address on a subnet — it answers "who's out there?" before you spend time asking "what's open on them?"

---

**Next:** [03 — Port Scanning Techniques](./03-port-scanning.md)
