# Network-Security-Labs

Practical labs and systems reports from my MCA (Cyber Security) coursework, documented with an emphasis on root causes, controls, and defensive architecture.

## Lab Index

| Lab | Topic | Tools / Environment | Key Controls & Takeaways |
| :--- | :--- | :--- | :--- |
| Lab 1–3 | Course Lab Reports | Linux / VMware | Foundational network & security exercises (update exact titles once verified) |
| Lab 4 | OpenVAS Vulnerability Scanning | OpenVAS | Asset discovery, patch prioritisation, and risk-based remediation |
| Lab 5 | DoS & DDoS Attacks | Kali Linux, Apache2, `hping3`, Slowloris, `iptables`/UFW | Connection exhaustion mechanics, rate limiting, and firewall/server hardening |
| Lab 6 | Priority & Multilevel-Queue Scheduling *(OS)* | `xv6-riscv`, QEMU, C | `struct proc` extensions, `setpriority()`, 3-queue MLFQ, turnaround benchmarking |
| Lab 7 | SQL Injection | Kali Linux, XAMPP, DVWA, `sqlmap` | Parameterised queries, input validation, and least-privilege DB accounts |
| Lab 8 | Cross-Site Scripting (XSS) | Kali Linux, DVWA | Reflected, Stored, and DOM XSS; `HttpOnly` cookies, CSP, and context-aware encoding |
| Lab 9 | MD5 Collision Attack | Kali Linux, `md5collgen`, `md5sum` | Hash-collision proof of concept and migration away from MD5 to SHA-256/SHA-3 |
| Lab 10 | Static Malware Detection | Static analysis tooling | Signature/feature inspection and triage before dynamic execution |

## Environment & Safety Note

All offensive/exploitation exercises were performed strictly in isolated local virtual machines (`VMware Workstation`, `127.0.0.1` / lab targets) for educational analysis and defensive verification.
