<div align="center">

# Rich (RichJJ98)
### Security Researcher · CVE Analysis & Architectural Root-Cause Research

*Cybersecurity professional & educator. Penetration testing, security research, and hands-on infosec education for students aged 10–15.*

[![edX](https://img.shields.io/badge/edX-JoelPecker-02262B?style=flat-square)](https://www.edx.org)
[![Series](https://img.shields.io/badge/Series-Understanding%20Why%20Secure%20Systems%20Fail-red?style=flat-square)](#-research-series)

</div>

---

## 🔍 Research Series: *Understanding Why Secure Systems Fail*

I write deep-dive, engineering-focused case studies on critical CVEs. The goal isn't to explain *what* a vulnerability is — it's to explain **why the engineering decisions behind it made sense at the time, and why they failed anyway.**

Every paper follows the same methodology (the **Rich Research Methodology / RRM**): architecture, trust boundaries, hidden assumptions, root cause, patch analysis, detection engineering, and — critically — a generalization section showing how the same failure pattern shows up in other products.

| CVE | Product | Severity | Focus |
|---|---|---|---|
| [CVE-2026-27876](https://github.com/RichJJ98/security-research/tree/main/research/CVE-2026-27876-grafana) | Grafana | 9.1 Critical | SQL Expressions → arbitrary file write → RCE via plugin trust chain |
| [CVE-2026-27880](https://github.com/RichJJ98/security-research/tree/main/research/CVE-2026-27880-grafana) | Grafana | 7.5 High | Unauthenticated feature-flag endpoint → unbounded memory read → DoS |
| [CVE-2026-23921](https://github.com/RichJJ98/security-research/tree/main/research/CVE-2026-23921-zabbix) | Zabbix | 8.7 High | Blind SQLi via `sortfield` parameter in API service layer |
| [CVE-2024-42327](https://github.com/RichJJ98/security-research/tree/main/research/CVE-2024-42327-zabbix) | Zabbix | 9.9 Critical | SQLi in Zabbix API (Harvard CS50/cybersecurity capstone project) |

*(Full methodology and index: [github.com/RichJJ98/security-research](https://github.com/RichJJ98/security-research))*

---

## 🧠 What I focus on

- **Root cause over reproduction** — understanding the trust assumption that failed, not just weaponizing a PoC
- **Vendor-neutral, evidence-based analysis** — every technical claim traced to a primary source (vendor advisory, commit, CVE record)
- **Cross-product generalization** — showing how one engineering mistake echoes across Zabbix, Grafana, Jenkins, GitLab, Vault, Kubernetes, and beyond
- **Security education** — translating this same rigor into classroom-friendly material for younger students learning the fundamentals

---

## 🛠️ Also building

- Hardware-hacking teaching devices (ESP32 / Pi Pico) for classroom demonstrations
- Cyberdeck builds for pentesting + didactic use
- Open-source tooling around embedded Linux and USB HID

---

## 📫 Find my work

- **GitHub:** you're already here
- **edX:** JoelPecker

</div>
