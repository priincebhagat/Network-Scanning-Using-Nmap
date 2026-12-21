# 04 — Service & Version Detection

Knowing a port is "open" only gets you so far. A port labeled `ftp` could be running dozens of different FTP server implementations, from a fully patched modern build to something a decade old with a known public exploit. Service and version detection is the step that turns a bare port list into something actually actionable.

## What `-sV` does

Once Nmap has found an open port, `-sV` sends it a series of probes and compares the response — banners, protocol handshakes, specific quirks in how the service replies — against a large database of known service signatures. Instead of just guessing a service from the port number (which is just a convention, not a guarantee), it tries to confirm what's actually running and which version.

This is slower than a plain port scan, since it has to hold a conversation with each open port rather than just checking whether it responds at all.

**Command:**
```bash
sudo nmap -sV 192.168.170.129
```

**Output:**

![Service and version detection scan showing exact software versions for all open ports](./screenshots/service-version-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-20 22:14 -0500
Nmap scan report for 192.168.170.129
Host is up (0.0020s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login?
514/tcp  open  shell       Netkit rshd
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp open  vnc         (protocol 3.3)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
MAC Address: 00:0C:29:6A:31:0D (VMware)
Service Info: Hosts: metasploitable.localdomain, irc.Metasploitable.LAN; OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/.
Nmap done: 1 IP address (1 host up) scanned in 57.11 seconds
```

**Interpretation:**

This scan actually gave me something useful — instead of just "port 21 is open and it's ftp," I now know it's running vsftpd 2.3.4, which I looked up and found has a known backdoor (CVE-2011-2523). Port 6667 is UnrealIRCd, another version with a famous built-in backdoor. Port 1524 even shows up labeled Metasploitable root shell directly in the output — Nmap recognized the exact banner because this VM is such a common practice target. A few old unencrypted protocols also got confirmed (telnet, rsh, rexec), along with outdated MySQL and PostgreSQL versions.

This scan took way longer than the earlier ones (57s vs under 10s) since Nmap has to actually talk to each service instead of just checking if it's open. One port (513) only came back as login? — the question mark means Nmap wasn't fully confident in its guess.

**Why this one:** This is the step that actually tells you if something's dangerous, not just that a port happens to be open. It's also setting me up for the NSE scripts section later in this project — a few of those scripts specifically target the exact software versions I found here.

---

**Next:** [05 — OS Detection](./05-os-detection.md)
