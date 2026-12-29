---
# the default layout is 'page'
icon: fas fa-info-circle
order: 5
---

Chris Pham is a Computer Science student at the University of Central Florida and a junior security researcher. He reviews open-source AI/ML tools, MCP servers, and code generators for security bugs and reports them privately to maintainers. He is also on UCF's CCDC and NCAE teams.

This blog holds his write-ups for Hack The Box machines and Sherlocks, picoCTF, and OverTheWire, plus notes from his home lab. His resume is on the [Docs](/docs/) page.

### Vulnerability disclosures

- **CVE-2026-130319**, [Velociraptor](https://docs.velociraptor.app/announcements/advisories/v0.77/cve-2026-130319/): missing authorization check in the `netstat()` VQL plugin (CWE-863)
- **GHSA-gpfp-xjq7-64hv** (High), ssh-mcp: command approval bypass via `split --filter` (CWE-863)
- **GHSA-j7qm-5jvr-886f** (High), Flowfile: sandbox bypass to RCE through pickle deserialization (CWE-502)
- **GHSA-vg6j-22r4-h39g** (High), xsdata: code injection in generated Python code (CWE-94)
- **GHSA-49m3-3jpr-xf5w** (High), yii2-starter-kit: a backend manager could assign itself the administrator role (CWE-269)
- **GHSA-cxxh-9rrg-vwp2** (High), jarvis-registry: SSRF through registered MCP server and agent URLs (CWE-918)
- **GHSA-x97g-5v53-g5cq** (High), mcp-shell-server: safe PATH ignored when spawning commands (CWE-426)
- **GHSA-jg65-7rr2-w5r2** (Moderate), go-swagger: code injection in generated CLI code (CWE-94)
- **GHSA-7f7v-prxh-g9m9** (Moderate), scalar_api_reference: XSS via unescaped inline script config (CWE-79)
- **GHSA-5v9w-pf6p-4j65** (Moderate), mongodb-lens: read-only mode bypass via `$out`/`$merge` (CWE-184)

### Current work

- **Email Spam Analyst** (contract, Upwork): reviews customer spam reports for an email service provider. Checks SPF, DKIM, and DMARC, traces the sending IP and provider, and logs each case under a written procedure.
- Coursework at UCF: Security in Computing, Computer Logic & Organization, Discrete Structures, Computer Science I.
- DFIR practice on CyberDefenders, HTB Sherlocks, and Blue Team Labs Online.

### Projects

- [Home SOC Lab](https://github.com/chrispham-cyber/home-soc-lab): Wazuh, Sysmon, and Suricata on three VMs. Ran 8 MITRE ATT&CK techniques from Kali and confirmed alerts for all 8, with a custom Wazuh rule where the default rules missed.
- [Second Look](https://github.com/chrispham-cyber/secondlook): scam checker for texts, screenshots, and documents. Combines an LLM, link checks, rules, and a trained classifier, with a sandboxed upload gate.
- [InjectBench](https://github.com/chrispham-cyber/injectbench): small benchmark of prompt-injection leaks on local LLMs through Ollama.
- [Log Triage Tool](https://github.com/chrispham-cyber/log-triage-tool) and [Phish Triage](https://github.com/chrispham-cyber/phish-triage): Python tools for SSH brute force in auth logs and for checking phishing emails.

### Competitions

🏆  1st Place, FlagOps INIT @ FIU 2025

🏆  1st Place, UBNetDef Lockdown V20 2026 (UCF Team03)

🥈  2nd Place, ShellHacks by Waymo (300+ teams)

🥉  3rd Place, UBNetDef Lockdown v19 2026

🥉  3rd Place, HackMiami XII 2025

🥉  3rd Place, Hack The Flag SFISSA 2024

Also competed with the UCF teams in HPCC4 and the WRCCDC Invitational (fall 2026).

### Certifications

ISC2 Certified in Cybersecurity (CC), 2025: [ID 2166799](https://drive.google.com/file/d/175reiPL9FvTDty4E_829dRcManqLOoYM/view?usp=sharing)

CompTIA Linux+, 2024: certificate 3K5P2KH1

CodePath Intermediate Cybersecurity, 2024: [credential 219886](https://drive.google.com/file/d/1yQm0ELcAhqzJYg3GDKOjL8MBtrKTjrv2/view?usp=sharing)

Google Cybersecurity Professional Certificate, 2023: [credential VG2VAD3AJEEX](https://drive.google.com/file/d/1FygBvxLnTAVakfteoXvAEF7CVVuZtYFs/view?usp=sharing)

### Contact

[GitHub](https://github.com/chrispham-cyber) · [LinkedIn](https://www.linkedin.com/in/chrispham9) · phnthanh2209@gmail.com
