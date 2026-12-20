# 03 — Port Scanning Techniques

This section covers five core scan types, each sending a different combination of TCP flags (or no flags, for UDP) and drawing a conclusion from how the target responds. All scans below were run from Kali Linux against Metasploitable 2 on an isolated lab network.

---

## 1. TCP Connect Scan (`-sT`)

**What it does:** Completes the full TCP three-way handshake (SYN → SYN-ACK → ACK) for every port. This is the only scan type that doesn't need raw socket access, so it works without root/sudo — but it's the easiest to detect, since the full connection is logged by the target's OS and most applications.

**Command:**
```bash
sudo nmap -sT 192.168.170.129
```

**Output:**

![TCP Connect scan showing 21 open ports on Metasploitable](./screenshots/tcp-connect-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-19 21:59 -0500
Nmap scan report for 192.168.170.129
Host is up (0.0023s latency).
Not shown: 977 closed tcp ports (conn-refused)
PORT     STATE SERVICE
21/tcp   open  ftp
22/tcp   open  ssh
23/tcp   open  telnet
25/tcp   open  smtp
53/tcp   open  domain
80/tcp   open  http
111/tcp  open  rpcbind
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
512/tcp  open  exec
513/tcp  open  login
514/tcp  open  shell
1099/tcp open  rmiregistry
1524/tcp open  ingreslock
2049/tcp open  nfs
2121/tcp open  ccproxy-ftp
3306/tcp open  mysql
5432/tcp open  postgresql
5900/tcp open  vnc
6000/tcp open  X11
6667/tcp open  irc
8009/tcp open  ajp13
8180/tcp open  unknown
MAC Address: 00:0C:29:6A:31:0D (VMware)
Nmap done: 1 IP address (1 host up) scanned in 4.68 seconds
```

**Interpretation:**
21 ports came back open — a very large attack surface for a single host, which is exactly the point of Metasploitable: it's deliberately loaded with outdated, vulnerable services for practice. Some standouts: `21/ftp` and `23/telnet` are both legacy, unencrypted protocols; `445/microsoft-ds` and `139/netbios-ssn` suggest SMB is exposed; `3306/mysql` and `5432/postgresql` mean both major databases are reachable directly; and `1524/ingreslock` is notable because it's historically been used as a backdoor port in exploit chains against this exact VM. This matches what's expected from a stock Metasploitable 2 install — it's intentionally this exposed.

One thing worth noting: `-sT` itself doesn't need root for the actual port-scanning step, since it completes the handshake using the OS's normal connect() call rather than crafting raw packets. But I ran this with `sudo` because without it, the command still fails with a "couldn't open a raw socket" error — that's because Nmap runs a host discovery step (an ARP ping, since the target is on the same local subnet) *before* it starts scanning ports, and that discovery step does require raw socket access regardless of which scan type you request. In practice, this means `sudo` is effectively required for almost every Nmap command on a local network, even ones that wouldn't otherwise need it.

**Why this one:** Use `-sT` when you don't have root privileges, or when you specifically want a scan that behaves like a normal application connection (useful for comparing against -sS later).

---

## 2. SYN Scan (`-sS`)

**What it does:** Also called a "half-open" scan. Sends only the `SYN` packet; if `SYN-ACK` comes back, Nmap immediately sends an `RST` instead of completing the handshake. No full connection is ever established, so it's faster and leaves a lighter footprint in most logs. Requires root/sudo for raw packet crafting.

**Command:**
```bash
sudo nmap -sS 192.168.170.129
```

**Output:**

![SYN scan showing the same 21 open ports as the TCP Connect scan](./screenshots/syn-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-19 22:08 -0500
Nmap scan report for 192.168.170.129
Host is up (0.00036s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE SERVICE
21/tcp   open  ftp
22/tcp   open  ssh
23/tcp   open  telnet
25/tcp   open  smtp
53/tcp   open  domain
80/tcp   open  http
111/tcp  open  rpcbind
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
512/tcp  open  exec
513/tcp  open  login
514/tcp  open  shell
1099/tcp open  rmiregistry
1524/tcp open  ingreslock
2049/tcp open  nfs
2121/tcp open  ccproxy-ftp
3306/tcp open  mysql
5432/tcp open  postgresql
5900/tcp open  vnc
6000/tcp open  X11
6667/tcp open  irc
8009/tcp open  ajp13
8180/tcp open  unknown
MAC Address: 00:0C:29:6A:31:0D (VMware)
Nmap done: 1 IP address (1 host up) scanned in 4.74 seconds
```

**Interpretation:**
Identical set of 21 open ports to the `-sT` scan above — as expected, since both scan types are answering the same underlying question ("is this port open?"), just via a different packet exchange. Scan time was essentially the same here (4.74s vs 4.68s), since on a fast local VM network the speed advantage of a half-open scan barely shows up — it becomes much more noticeable scanning over a real network or scanning many hosts/ports at once.

One subtle difference worth noting: the "Not shown" line reads `(conn-refused)` in the `-sT` output but `(reset)` here. That reflects the different mechanism each scan uses to conclude a port is closed — `-sT` gets a full connection refusal from the OS, while `-sS` only ever sees a bare RST packet in response to its SYN probe, consistent with the half-open design described above.

**Why this one:** This is Nmap's default scan type for a reason — it's the standard choice in real penetration testing engagements where speed and stealth both matter.

---

## 3. UDP Scan (`-sU`)

**What it does:** UDP has no handshake, so Nmap can't confirm "open" the way it does with TCP. It sends a UDP packet; if it gets an ICMP "port unreachable" message back, the port is **closed**. If there's no response at all, Nmap reports **open|filtered** — it genuinely can't tell whether the port is open or a firewall is silently dropping the probe. This makes UDP scanning inherently slower and less certain than TCP scanning.

**Command:**
```bash
sudo nmap -sU -p 53 192.168.170.129
```

**Output:**

![UDP scan showing port 53 (DNS) open](./screenshots/udp-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-19 22:38 -0500
Nmap scan report for 192.168.170.129
Host is up (0.00058s latency).

PORT    STATE SERVICE
53/udp  open  domain
MAC Address: 00:0C:29:6A:31:0D (VMware)

Nmap done: 1 IP address (1 host up) scanned in 4.76 seconds
```

**Interpretation:**
Port 53 came back cleanly as **open** rather than the ambiguous `open|filtered` state — this happens because Nmap got a real response from the DNS service itself, not just silence (which is what produces the ambiguous result). This lines up with the `53/tcp domain` entry seen in both TCP scans above: Metasploitable runs its DNS service on both TCP and UDP, as is normal for DNS.

Scan time (4.76s) was close to the TCP scans, but that's only because I limited this scan to a single port (`-p 53`) rather than the default top 1000 ports. A full UDP sweep of all common ports would take noticeably longer than the equivalent TCP scan, since Nmap has to wait out a timeout on every port that doesn't respond, rather than getting an immediate RST like it does with TCP.

**Why this one:** Use `-sU` specifically when you care about UDP-based services — DNS (53), SNMP (161), DHCP, etc. — since the TCP scans above will never see these at all.

---

## 4. FIN Scan (`-sF`)

**What it does:** Sends a packet with only the `FIN` flag set, which is a packet that shouldn't arrive outside of an existing connection. Per the TCP spec, a closed port should respond with `RST`, while an open port should silently ignore it. This behavior can sometimes slip past simple firewalls or packet filters that only look for `SYN` packets.

**Command:**
```bash
sudo nmap -sF 192.168.170.129
```

**Output:**

![FIN scan showing every port as open|filtered](./screenshots/fin-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-19 22:42 -0500
Nmap scan report for 192.168.170.129
Host is up (0.0029s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE         SERVICE
21/tcp   open|filtered ftp
22/tcp   open|filtered ssh
23/tcp   open|filtered telnet
25/tcp   open|filtered smtp
53/tcp   open|filtered domain
80/tcp   open|filtered http
111/tcp  open|filtered rpcbind
139/tcp  open|filtered netbios-ssn
445/tcp  open|filtered microsoft-ds
512/tcp  open|filtered exec
513/tcp  open|filtered login
514/tcp  open|filtered shell
1099/tcp open|filtered rmiregistry
1524/tcp open|filtered ingreslock
2049/tcp open|filtered nfs
2121/tcp open|filtered ccproxy-ftp
3306/tcp open|filtered mysql
5432/tcp open|filtered postgresql
5900/tcp open|filtered vnc
6000/tcp open|filtered X11
6667/tcp open|filtered irc
8009/tcp open|filtered ajp13
8180/tcp open|filtered unknown
MAC Address: 00:0C:29:6A:31:0D (VMware)
Nmap done: 1 IP address (1 host up) scanned in 7.08 seconds
```

**Interpretation:**
This did **not** match the SYN scan results the way the cheat sheet's description implies. Instead of a clean split between open and closed ports, every single port I know to be open (from the `-sT`/`-sS` scans) came back as the ambiguous **open|filtered** state. This is actually the expected real-world outcome against a Linux target, not an error: FIN scans rely on closed ports replying with an RST per RFC 793, but Linux's TCP stack doesn't reliably follow that behavior for FIN probes, so Nmap can't distinguish "open" from "silently dropped" and reports the combined state across the board. This is a good concrete example of why the FIN scan's stealth/evasion value comes with a real cost in certainty — it trades a clear answer for a quieter probe, and on a Linux target like this one, it barely gives you an answer at all. (The note about Windows targets in the cheat sheet cuts the other way too — Windows also doesn't follow the RFC correctly, so this scan type is unreliable against both major OS families, just for different underlying reasons.)

**Why this one:** Useful as a firewall-evasion technique and for comparing against SYN scan results to spot inconsistent filtering — though as shown here, "inconsistent" can also mean "uninformative" against certain targets.

---

## 5. Xmas Scan (`-sX`)

**What it does:** Sends a packet with `FIN`, `PSH`, and `URG` flags all set at once — lighting up the packet like a "Christmas tree," which gives the scan its name. Like the FIN scan, it relies on closed ports sending `RST` and open ports staying silent, so it has the same Windows-related reliability caveat.

**Command:**
```bash
sudo nmap -sX 192.168.170.129
```

**Output:**

![Xmas scan showing every port as open|filtered, identical to the FIN scan](./screenshots/xmas-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-19 22:45 -0500
Nmap scan report for 192.168.170.129
Host is up (0.0030s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE         SERVICE
21/tcp   open|filtered ftp
22/tcp   open|filtered ssh
23/tcp   open|filtered telnet
25/tcp   open|filtered smtp
53/tcp   open|filtered domain
80/tcp   open|filtered http
111/tcp  open|filtered rpcbind
139/tcp  open|filtered netbios-ssn
445/tcp  open|filtered microsoft-ds
512/tcp  open|filtered exec
513/tcp  open|filtered login
514/tcp  open|filtered shell
1099/tcp open|filtered rmiregistry
1524/tcp open|filtered ingreslock
2049/tcp open|filtered nfs
2121/tcp open|filtered ccproxy-ftp
3306/tcp open|filtered mysql
5432/tcp open|filtered postgresql
5900/tcp open|filtered vnc
6000/tcp open|filtered X11
6667/tcp open|filtered irc
8009/tcp open|filtered ajp13
8180/tcp open|filtered unknown
MAC Address: 00:0C:29:6A:31:0D (VMware)
Nmap done: 1 IP address (1 host up) scanned in 8.53 seconds
```

**Interpretation:**
Identical result to the FIN scan above — every port reported as **open|filtered**, with no meaningful difference despite Xmas sending three flags (`FIN`, `PSH`, `URG`) instead of just one. This confirms the open|filtered outcome in the previous section wasn't a one-off fluke of the FIN probe specifically — it's a consistent property of scanning a Linux target with any scan technique that depends on the RFC 793 "closed ports send RST" assumption. Both FIN and Xmas fail to get a clean answer here for the same underlying reason. Scan time was slightly longer (8.53s vs 7.08s for FIN), which tracks with Xmas being a marginally heavier probe, though the difference is small enough on a local network to not be very meaningful.

The practical takeaway: on a Linux target, FIN and Xmas scans don't actually give you more information than a SYN scan already did — their real value only shows up in scenarios where a simple firewall is specifically filtering SYN packets and letting these unusual flag combinations through unnoticed.

**Why this one:** Another stealth/evasion variant — mainly useful to know for situations where simpler scans get blocked by basic signature-based filters.

---

## Comparison Summary

| Scan Type | Root Required | Speed | Detectability | Best Used For |
|---|---|---|---|---|
| TCP Connect (`-sT`) | No* | Slower | High (fully logged) | No-root environments, baseline scans |
| SYN (`-sS`) | Yes | Fast | Lower (half-open) | Default choice for most engagements |
| UDP (`-sU`) | Yes | Slow | Medium | DNS, SNMP, and other UDP services |
| FIN (`-sF`) | Yes | Fast | Lower, but often uninformative on Linux (saw open\|filtered everywhere) | Bypassing basic SYN-only filters; unreliable against Linux and Windows alike |
| Xmas (`-sX`) | Yes | Fast | Same as FIN | Same as FIN; gave identical ambiguous results in this lab |

*\*`-sT` doesn't need root for the port-scan phase itself, but in practice `sudo` was still required here because Nmap's default host discovery step (ARP ping on the local subnet) needs raw socket access regardless of scan type.*

---

**Next:** [04 — Service & Version Detection](./04-service-version-detection.md)
