---
# the default layout is 'page'
icon: fas fa-file-alt
order: 4
---

# Resume

## Education

**University of Central Florida**, Orlando, FL

B.S. in Computer Science, GPA 4.00, January 2026 to September 2029 (expected)

---

## Experience

**Email Spam Analyst** (contract, Upwork, remote), November 2026 to present

- Analyze customer spam reports for a small email service provider: check SPF, DKIM, and DMARC in MXToolbox, trace the sending IP, and check blocklists
- Find the originating IP, look up its owner, ASN, and PTR record, and identify the sending provider and its abuse contact
- Follow a detailed written procedure to log each case and recommend whether to escalate it or close it

---

## Vulnerability Disclosure

Private disclosure to maintainers, October 2026 to present. 1 CVE and 9 published GitHub security advisories crediting chrispham-cyber.

- **CVE-2026-130319**, [Velociraptor](https://docs.velociraptor.app/announcements/advisories/v0.77/cve-2026-130319/): missing authorization check in the `netstat()` VQL plugin let a low-privilege analyst list the server's live sockets and process IDs (CWE-863)
- **GHSA-gpfp-xjq7-64hv** (High, CVSS 8.8), ssh-mcp: command approval bypass via `split --filter` (CWE-863)
- **GHSA-j7qm-5jvr-886f** (High, CVSS 8.8), Flowfile: sandbox bypass to RCE through pickle deserialization (CWE-502)
- **GHSA-vg6j-22r4-h39g** (High, CVSS 8.8), xsdata: code injection in generated Python code (CWE-94)
- **GHSA-49m3-3jpr-xf5w** (High, CVSS 8.8), yii2-starter-kit: a backend manager could assign itself the administrator role (CWE-269)
- **GHSA-cxxh-9rrg-vwp2** (High, CVSS 8.5), jarvis-registry: SSRF through registered MCP server and agent URLs (CWE-918)
- **GHSA-x97g-5v53-g5cq** (High, CVSS 7.0), mcp-shell-server: safe PATH ignored when spawning commands (CWE-426)
- **GHSA-jg65-7rr2-w5r2** (Moderate), go-swagger: code injection in generated CLI code (CWE-94)
- **GHSA-7f7v-prxh-g9m9** (Moderate), scalar_api_reference: XSS via unescaped inline script config (CWE-79)
- **GHSA-5v9w-pf6p-4j65** (Moderate), mongodb-lens: read-only mode bypass via `$out`/`$merge` (CWE-184)

---

## Projects

**Home Detection Lab** ([GitHub](https://github.com/chrispham-cyber/home-soc-lab)), September 2026

- Wazuh, a Windows 11 endpoint with Sysmon, and a Kali attacker on three ARM64 VMs
- Ran 8 MITRE ATT&CK techniques (brute force, encoded PowerShell, certutil download, discovery commands, nmap scan) and confirmed Wazuh alerts for all 8
- Wrote a custom Wazuh rule (T1033) where the default rules missed `whoami.exe`
- Added Suricata after host logs alone did not catch the nmap scan

**Second Look: AI Scam Checker** ([GitHub](https://github.com/chrispham-cyber/secondlook)), October 2026

- Checks a text, screenshot, PDF, or Word file for scams and explains the result in plain language for older adults
- Combines an LLM, link checks, rules, and a trained classifier: F1 0.97 with 1% false alarms on a held-out set
- Sandboxed upload gate blocked 15 of 15 attack files with 0 false blocks on 25 real files
- 124 automated tests (79% coverage), GitHub Actions CI, Docker Compose
- Python, FastAPI, Next.js, scikit-learn, Claude API, Ollama

**InjectBench** ([GitHub](https://github.com/chrispham-cyber/injectbench)), November 2026

- Small benchmark that tests prompt-injection leaks on 3 local LLMs through Ollama, in chat and as an agent
- A hardened system prompt did not reduce leaks. A code-level check at the send tool cut agent leaks to 0%
- Python, FastAPI, Next.js, pytest, GitHub Actions

**Log Triage Tool** ([GitHub](https://github.com/chrispham-cyber/log-triage-tool)) and **Phish Triage** ([GitHub](https://github.com/chrispham-cyber/phish-triage))

- Python tools that flag SSH brute force in auth logs and check `.eml` files for SPF/DKIM/DMARC failures, spoofed headers, mismatched links, and risky attachments

---

## Certifications

- ISC2 Certified in Cybersecurity (CC), 2025, ID 2166799
- CompTIA Linux+, 2024, certificate 3K5P2KH1
- CodePath Intermediate Cybersecurity, 2024, credential 219886
- Google Cybersecurity Professional Certificate, 2023, credential VG2VAD3AJEEX

## Competitions and Teams

- Member of the CCDC and NCAE teams at UCF
- 1st place, FlagOps INIT @ FIU and UBNetDef Lockdown V20 (UCF Team03)
- 2nd place, ShellHacks by Waymo (300+ teams)
- 3rd place, HackMiami XII, SFISSA CTF, and UBNetDef Lockdown v19
- Also competed in HPCC4 and the WRCCDC Invitational (fall 2026)

## Labs and Practice

- 245 PortSwigger Web Security Academy labs across 36 topics
- Investigation reports for 194 CyberDefenders labs, 45 HTB Sherlocks, and 36 Blue Team Labs Online challenges
- pwn.college System Security, 88 of 95 levels
- 100+ CTF challenges on Hack The Box, TryHackMe, and picoCTF

---

## Skills

- **Languages:** Python, Bash, PowerShell, SQL, C, C++, Java
- **Blue team:** Wazuh, Splunk, Microsoft Sentinel (KQL), Suricata, Sysmon, Wireshark, Volatility, Velociraptor, KAPE, MITRE ATT&CK
- **Offensive and RE:** Burp Suite, Nmap, Metasploit, John the Ripper, hashcat, pwntools, Ghidra, radare2, YARA
- **Platforms:** Kali Linux, Ubuntu, Windows Server, Docker, VMware

---

## Coursework

- UCF, fall 2026: Security in Computing, Computer Logic & Organization, Discrete Structures, Computer Science I
