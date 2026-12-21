# 10 — Packet-Level Analysis (Wireshark)

Every earlier section described what Nmap *should* be doing based on the TCP spec — SYN, SYN-ACK, RST, and so on. This section actually captures the real packets with Wireshark to see that mechanism happen on the wire, instead of just trusting the theory from section 01.

## Setup

1. Opened Wireshark on Kali and started a live capture on `eth0` (the interface on the same subnet as Metasploitable)
2. In a separate terminal, ran a simple SYN scan against one port:
   ```bash
   sudo nmap -sS -p 80 192.168.170.129
   ```
3. Stopped the capture once the scan finished
4. Applied a display filter to isolate just this exchange, hiding unrelated DNS/ARP background traffic:
   ```
   ip.addr == 192.168.170.129 && tcp.port == 80
   ```

**Output:**

![Wireshark capture showing the 3-packet SYN scan exchange](./screenshots/wireshark-syn-scan.png)

The filter reduced 148 total captured packets down to exactly 3 relevant ones:

| No. | Source | Destination | Info |
|---|---|---|---|
| 72 | 192.168.170.128 (Kali) | 192.168.170.129 (Metasploitable) | `51376 → 80 [SYN] Seq=0` |
| 73 | 192.168.170.129 (Metasploitable) | 192.168.170.128 (Kali) | `80 → 51376 [SYN, ACK] Seq=0` |
| 74 | 192.168.170.128 (Kali) | 192.168.170.129 (Metasploitable) | `51376 → 80 [RST] Seq=1` |

**Interpretation:**

This is the clearest confirmation in the whole project that the SYN scan actually works the way section 01 described it, rather than just taking that explanation on faith. Three packets, in order:

1. **Packet 72** — Kali sends a `SYN` to port 80. This is the scan's opening probe.
2. **Packet 73** — Metasploitable replies with `SYN, ACK`, meaning the port is open and willing to accept a connection.
3. **Packet 74** — Instead of completing the handshake with a final `ACK` (which a real connection would do), Kali sends an `RST` instead. This is the "half-open" part of a SYN scan — Nmap got the answer it needed from the SYN-ACK alone and tore down the connection immediately rather than actually connecting.

This matches exactly what the comparison table in `01-basics.md` predicted: SYN → SYN-ACK means open, and Nmap confirms it without ever finishing a real connection. Seeing it as three real packets on the wire, rather than just reading about it, made this a lot more concrete than the theory alone.

**Why this matters:** This ties the whole project together — everything from section 01's explanation through section 09's combined scan is, underneath, just variations of this same kind of packet exchange. Watching it happen directly in Wireshark is the most convincing way to show that these scans aren't black boxes — they're built from a small, well-defined set of packet-level behaviors.

---

This is the final section of the project. Together, these ten files walk through the full Nmap scanning workflow — from understanding the protocol basics, through host discovery, port scanning, service and OS fingerprinting, vulnerability detection, timing considerations, output formats, a combined real-world scan, and finally down to the actual packets on the wire that make all of it possible.
