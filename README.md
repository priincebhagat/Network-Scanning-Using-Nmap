# Network Scanning Using Nmap

A hands-on project documenting Nmap commands, techniques, and output analysis, built while learning network scanning fundamentals in Kali Linux.

## Why this project

Nmap has dozens of flags and scan types, and it's easy to memorize commands without understanding what they actually do on the wire. This project walks through the scanning workflow a pentester or security analyst would follow — not just listing commands, but showing what each one outputs, what that output means, and why you'd pick it over an alternative.

## Lab setup

- **Attacker machine:** Kali Linux (VirtualBox/VMware)
- **Target machine:** Metasploitable 2
- **Network:** Host-only / isolated NAT network — no scanning of systems outside this lab without explicit permission

| Machine | Role | IP |
|---|---|---|
| Kali Linux | Attacker | 192.168.170.128 |
| Metasploitable 2 | Target | 192.168.170..129 |

## Contents

1. [Nmap Basics](./01-basics.md)
2. [Host Discovery](./02-host-discovery.md)
3. [Port Scanning Techniques](./03-port-scanning.md)
4. [Service & Version Detection](./04-service-version-detection.md)
5. [OS Detection](./05-os-detection.md)
6. [NSE Scripts](./06-nse-scripts.md)
7. [Timing & Evasion](./07-timing-evasion.md)
8. [Output Formats](./08-output-formats.md)
9. [Full Workflow Example](./09-full-workflow.md)
10. [Packet-Level Analysis (Wireshark)](./10-wireshark-analysis.md)

## How each section is documented

Every command in this repo follows the same format:

- **Command** — the exact syntax and what each flag does
- **Output** — a screenshot or pasted terminal output from the lab
- **Interpretation** — what the result tells you about the target
- **Why this one** — when you'd choose this command over a similar alternative

## Disclaimer

All scans in this repository were performed against systems I own (a personal lab environment). This project is for educational purposes only. Unauthorized scanning of networks you don't own or have permission to test is illegal in most jurisdictions.

## Author

Prince Bhagat — B.Sc. IT student, building toward a career in cybersecurity (cloud security / penetration testing focus).
[LinkedIn](https://www.linkedin.com/in/priincebhagat) · [GitHub](https://github.com/priincebhagat)

---

**Next:** [01 — Nmap Basics](./01-basics.md)
