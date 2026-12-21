# 05 — OS Detection

## What `-O` does

This flag tries to guess what operating system the target is running. It sends a bunch of TCP/IP probes and looks at small quirks in how the target responds — things like TTL values, window sizes, and how it handles weird packets — then compares that against Nmap's database of known OS fingerprints.

**Command:**
```bash
sudo nmap -O 192.168.170.129
```

**Output:**

![OS detection scan result, part 1 — scan and TCP/IP fingerprint](./screenshots/os-detection-scan-1.png)

![OS detection scan result, part 2 — network distance and completion](./screenshots/os-detection-scan-2.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-20 22:39 -0500
Nmap scan report for 192.168.170.129
Host is up (0.00092s latency).
Not shown: 977 closed tcp ports (reset)
[... 21 open ports, same as previous scans ...]
MAC Address: 00:0C:29:6A:31:0D (VMware)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ )
TCP/IP fingerprint:
OS:SCAN(V=7.991%E=4%D=12/20%OT=21%CT=1%CU=43342%PV=Y%DS=1%DC=D%G=Y%M=000C29
...
Network Distance: 1 hop
OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 16.14 seconds
```

**Interpretation:**

Nmap couldn't confirm an exact OS match, even though I know this is Linux since I set up the VM myself. This is probably because Metasploitable runs a really old kernel (2.6 series) that doesn't closely match anything in Nmap's fingerprint database. It also showed "Network Distance: 1 hop," meaning the target is on the same local network with nothing in between.

**Why this one:** Even a "no match" result is useful — it shows that OS detection is a best-effort guess based on a fingerprint database, not something guaranteed to always succeed, especially against older or less common systems.

---

**Next:** [06 — NSE Scripts](./06-nse-scripts.md)
