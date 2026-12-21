# 08 — Output Formats

## Why output formats matter

Everything so far has just printed to the terminal, which is fine for reading it myself but not great if I want to feed results into another tool, search through old scans later, or keep a permanent record. Nmap can save output in a few different formats at once using `-oA` (output All formats).

**Command:**
```bash
mkdir nmap-output
cd nmap-output
sudo nmap -sV -p 21,22,80 192.168.170.129 -oA metasploitable-scan
```

**Output:**

![Three output files created: .nmap, .xml, .gnmap](./screenshots/output-formats-scan.png)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-21 06:00 -0500
Nmap scan report for 192.168.170.129
Host is up (0.00076s latency).

PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 2.3.4
22/tcp open  ssh     OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
80/tcp open  http    Apache httpd 2.2.8 ((Ubuntu) DAV/2)
MAC Address: 00:0C:29:6A:31:0D (VMware)
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 10.96 seconds
```

Running `ls` afterward shows three files were created:
```
metasploitable-scan.gnmap  metasploitable-scan.nmap  metasploitable-scan.xml
```

- **`.nmap`** — plain text, basically identical to what prints to the terminal
- **`.xml`** — structured XML, meant to be parsed by other tools or scripts rather than read directly
- **`.gnmap`** — "grepable" format, one line per host, designed to be easy to search with `grep`

**A look at the XML output:**
```bash
cat metasploitable-scan.xml | head -20
```

![Snippet of the XML output showing structured scan data](./screenshots/xml-output-snippet.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nmaprun>
<?xml-stylesheet href="file:///usr/share/nmap/nmap.xsl" type="text/xsl"?>
<!-- Nmap 7.991 scan initiated Mon Dec 21 06:00:23 2026 as: /usr/lib/nmap/nmap -sV -p 21,22,80 -oA metasploitable-scan 192.168.170.129 -->
<nmaprun scanner="nmap" args="..." start="1797850823" ... version="7.991" xmloutputversion="1.05">
<scaninfo type="syn" protocol="tcp" numservices="3" services="21-22,80"/>
...
<port protocol="tcp" portid="21"><state state="open" reason="syn-ack" reason_ttl="64"/><service name="ftp" product="vsftpd" version="2.3.4" ostype="Unix" method="probed" conf="10"><cpe>cpe:/a:vsftpd:vsftpd:2.3.4</cpe></service></port>
```

**Interpretation:**

The plain `.nmap` output looks exactly like what I've already seen in the terminal for every scan so far — nothing new there. The XML output is a lot more interesting even just looking at a short snippet: it's tagging everything, the port number, the state, the exact service, product name, and version, all as structured fields (like `product="vsftpd" version="2.3.4"`) instead of plain text. This is the format that would actually make sense to feed into a script or another security tool, since it can be parsed reliably without guessing where one piece of info ends and another starts.

I didn't look at the `.gnmap` file in detail here, but based on its name and purpose, it's meant for quick command-line searching with `grep` across many scan results at once — useful if you've got dozens of saved scans and want to quickly find, say, every host that had port 21 open.

**Why this one:** A scan that only prints to the terminal is gone the moment you close it. Saving in multiple formats means the result can be looked at again later, searched, or automatically processed by another tool — which matters a lot more once you're scanning more than one target at a time.

---

**Next:** [09 — Full Workflow Example](./09-full-workflow.md)
