# 09 — Full Workflow Example

## Putting it all together

Every earlier section in this project looked at one technique in isolation — just host discovery, just port scanning, just service detection, and so on. In a real assessment you wouldn't run these one at a time with long pauses in between; you'd combine them into one comprehensive scan. This section does exactly that: one single command covering SYN scanning, service/version detection, OS detection, and the full vulnerability script set, run against all the interesting ports I'd already found across sections 02–06.

**Command:**
```bash
sudo nmap -sS -sV -O --script vuln -p 21,22,23,53,80,139,445,1524,3306,5432,6667,8180 192.168.170.129
```

**Output:**

![Full workflow scan — part 1: vsftpd backdoor exploit confirmed](./screenshots/full-workflow-scan-1.png)

![Full workflow scan — part 2: web vulnerabilities and directory enumeration](./screenshots/full-workflow-scan-2.png)

![Full workflow scan — part 3: Slowloris DoS and SSL/TLS vulnerabilities](./screenshots/full-workflow-scan-3.png)

![Full workflow scan — part 4: weak DH params and UnrealIRCd backdoor](./screenshots/full-workflow-scan-4.png)

![Full workflow scan — part 5: OS guesses and scan completion](./screenshots/full-workflow-scan-5.png)

**Key findings from this combined scan:**

- **`21/tcp` — vsftpd 2.3.4 backdoor**: Same result as section 06 — exploited and confirmed root access (`uid=0(root) gid=0(root)`).
- **`80/tcp` — web app issues**: Found CSRF-exposed forms across TWiki and Mutillidae (both known-vulnerable apps bundled with Metasploitable), plus several interesting exposed directories (`/phpinfo.php`, `/phpMyAdmin/`, `/doc/`) via `http-enum`.
- **`80/tcp` — Slowloris DoS**: Flagged as "LIKELY VULNERABLE" — a well-known attack that exhausts a web server's connections by opening many and never completing them.
- **`5432/tcp` — SSL/TLS weaknesses**: Found CCS Injection (CVE-2014-0224), POODLE (CVE-2014-3566), and weak Diffie-Hellman parameters — all old SSL/TLS vulnerabilities, consistent with how outdated this whole VM is.
- **`6667/tcp` — UnrealIRCd backdoor**: Same finding as section 06, confirmed again here.
- **OS detection**: Same inconclusive result as section 05 — Nmap guessed several old Linux kernel versions (2.6.x, 2.4.x) at 93–97% confidence but couldn't commit to an exact match, noting "test conditions non-ideal."

**Interpretation:**

This single command essentially reproduced everything from sections 02 through 06, just all at once instead of step by step. What stood out most to me is that running every technique together actually surfaced more than any individual scan did on its own — the SSL/TLS issues and the Slowloris DoS warning didn't show up in my earlier, narrower scans, since those used plain port/service scans without the `vuln` script set active on every port.

The scan took a long time — 1302 seconds, about 21.7 minutes — which makes sense given it was running OS detection, version detection, and dozens of vulnerability scripts across 12 different ports in one go. This is the real tradeoff of a broad, combined scan: more complete results, but much slower than any single targeted scan from the earlier sections.

**Why this one:** This is what an actual assessment looks like in practice — not ten separate commands run one at a time, but one planned scan that covers discovery, identification, and vulnerability checking together, built from everything learned in the earlier, narrower sections.

---

**Next:** [10 — Packet-Level Analysis (Wireshark)](./10-wireshark-analysis.md)
