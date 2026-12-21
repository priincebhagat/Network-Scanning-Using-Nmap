# 07 — Timing & Evasion

## What timing templates do

Nmap has six timing templates, `-T0` (slowest/sneakiest) through `-T5` (fastest/most aggressive). They control how long Nmap waits between probes and how many it sends in parallel. A faster scan finishes quicker but is easier to notice in logs or by an intrusion detection system; a slower scan is quieter but takes much longer.

To actually see the difference, I ran the same scan on the same 3 ports twice — once fast, once slow.

**Commands:**
```bash
sudo nmap -T4 -p 21,22,80 192.168.170.129
sudo nmap -T1 -p 21,22,80 192.168.170.129
```

**Output — T4 (aggressive):**

![T4 timing scan, completed in 4.66 seconds](./screenshots/timing-t4-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-21 05:37 -0500
Nmap scan report for 192.168.170.129
Host is up (0.00095s latency).

PORT   STATE SERVICE
21/tcp open  ftp
22/tcp open  ssh
80/tcp open  http
MAC Address: 00:0C:29:6A:31:0D (VMware)

Nmap done: 1 IP address (1 host up) scanned in 4.66 seconds
```

**Output — T1 (sneaky):**

![T1 timing scan, completed in 64.66 seconds](./screenshots/timing-t1-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-21 05:37 -0500
Nmap scan report for 192.168.170.129
Host is up (0.0011s latency).

PORT   STATE SERVICE
21/tcp open  ftp
22/tcp open  ssh
80/tcp open  http
MAC Address: 00:0C:29:6A:31:0D (VMware)

Nmap done: 1 IP address (1 host up) scanned in 64.66 seconds
```

**Interpretation:**

Same 3 ports, same target, exact same result — but a huge time difference. `-T4` took 4.66 seconds, `-T1` took 64.66 seconds. That's about 14x slower. This makes sense since `-T1` deliberately adds delays between each probe so the scan doesn't look like a burst of traffic in the target's logs, while `-T4` just sends probes as fast as it reasonably can.

This really only matters in a real engagement — on this lab, both scans got the exact same answer, so the timing choice doesn't change what I found, only how fast and how noisy it was getting there.

**Why this one:** In practice, `-T4` is fine for a lab or an authorized test where stealth doesn't matter, but `-T1` or `-T0` would be the choice if the goal was avoiding detection by an IDS or log monitoring — at the cost of a scan that can take drastically longer.

---

**Next:** [08 — Output Formats](./08-output-formats.md)
