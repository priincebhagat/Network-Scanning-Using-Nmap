# 06 — NSE Scripts

## What NSE is

NSE (Nmap Scripting Engine) lets Nmap run extra scripts against a target beyond just checking ports. The `vuln` category specifically checks for known vulnerabilities — and since I already found two suspicious services in section 04 (vsftpd 2.3.4 and UnrealIRCd), this is where I actually test whether those are really exploitable.

**Command:**
```bash
sudo nmap --script vuln -p 21,6667 192.168.170.129
```

**Output:**

![NSE vuln scripts confirming and exploiting both backdoors](./screenshots/nse-vuln-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-21 04:56 -0500
Nmap scan report for 192.168.170.129
Host is up (0.00052s latency).

PORT     STATE SERVICE
21/tcp   open  ftp
| ftp-vsftpd-backdoor:
|   VULNERABLE:
|   vsFTPd version 2.3.4 backdoor
|     State: VULNERABLE (Exploitable)
|     IDs:  BID:48539  CVE:CVE-2011-2523
|       vsFTPd version 2.3.4 backdoor, this was reported on 2011-07-04.
|     Disclosure date: 2011-07-03
|     Exploit results:
|       Shell command: id
|       Results: uid=0(root) gid=0(root)
|     References:
|       http://scarybeastsecurity.blogspot.com/2011/07/alert-vsftpd-download-backdoored.html
|       https://www.securityfocus.com/bid/48539
|       https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2011-2523
|_      https://github.com/rapid7/metasploit-framework/blob/master/modules/exploits/unix/ftp/vsftpd_234_backdoor.rb
6667/tcp open  irc
|_irc-unrealircd-backdoor: Looks like trojaned version of unrealircd. See http://seclists.org/fulldisclosure/2010/Jun/277
MAC Address: 00:0C:29:6A:31:0D (VMware)

Nmap done: 1 IP address (1 host up) scanned in 23.80 seconds
```

**Interpretation:**

This is the most important result in the whole project. The `ftp-vsftpd-backdoor` script didn't just say "this is vulnerable" — it actually ran the exploit and got a shell, and the proof is right there: `Results: uid=0(root) gid=0(root)`. That means the script got full root access on the target through this one backdoor. It also gave me the exact CVE (CVE-2011-2523) and a direct link to the Metasploit module for this exploit.

The second script, `irc-unrealircd-backdoor`, also confirmed port 6667 is running a trojaned version of UnrealIRCd — it didn't exploit it the same way, but it directly identified it as backdoored, matching what I already suspected from the version detection scan.

Going from "port is open" (section 03) to "here's what's running" (section 04) to "this is actually exploitable and I have root to prove it" (this section) is the complete picture of why each step in this workflow matters — none of the earlier steps would have told me this on their own.

**Why this one:** This is the whole point of a vulnerability scan — confirming that an identified service isn't just outdated, but is actually exploitable right now.

---

**Next:** [07 — Timing & Evasion](./07-timing-evasion.md)
