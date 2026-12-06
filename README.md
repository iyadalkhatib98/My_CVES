<div align="center">

# Security Advisories

**Vulnerability research by Iyad Alkhatib ([@hack4_fun](https://hackerone.com/hack4_fun))**

[![CVEs](https://img.shields.io/badge/CVEs-7-red?style=flat-square)](#advisories)
[![Vendors](https://img.shields.io/badge/vendors-5-blue?style=flat-square)](#advisories)
[![Disclosure](https://img.shields.io/badge/disclosure-coordinated-brightgreen?style=flat-square)](#disclosure-policy)
[![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](LICENSE)

[![HackerOne](https://img.shields.io/badge/HackerOne-hack4__fun-494649?style=flat-square&logo=hackerone&logoColor=white)](https://hackerone.com/hack4_fun)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Iyad%20Alkhatib-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iyad-alkhatib-313b8a212)
[![X](https://img.shields.io/badge/X-@hack4__fun-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/hack4_fun)

</div>

This repository holds the technical write-ups for the CVEs I found, alone or with other researchers. Each advisory gives the affected product and versions, the root cause, a minimal proof of concept, the impact and how to fix it. These pages are the references linked from the official CVE and NVD records.

## Advisories

| CVE | Product | Vulnerability | CWE | CVSS 3.1 | Published |
|-----|---------|---------------|-----|:--------:|:---------:|
| [CVE-2025-65231](CVE-2025-65231/) | Barix Instreamer ≤ 04.06 | Stored XSS – I/O & Serial (CTS command) | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) | 6.1 Medium | 2025-12-08 |
| [CVE-2025-65230](CVE-2025-65230/) | Barix Instreamer 04.05 / 04.06 | Stored XSS – Streaming Destination | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) | 5.4 Medium | 2025-12-08 |
| [CVE-2025-65229](CVE-2025-65229/) | Lyrion Music Server ≤ 9.0.3 | Stored XSS – Player Name | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) | 4.6 Medium | 2025-12-08 |
| [CVE-2025-65228](CVE-2025-65228/) | R.V.R. Elettronica TLK302T 1.5.1799 | Stored XSS – Port Alias | [CWE-79](https://cwe.mitre.org/data/definitions/79.html) | 3.5 Low | 2025-12-08 |
| [CVE-2025-63953](CVE-2025-63953/) | Magewell Ultra Encode 2.3.206 | CSRF – admin account creation | [CWE-352](https://cwe.mitre.org/data/definitions/352.html) | 6.5 Medium | 2025-11-24 |
| [CVE-2025-63952](CVE-2025-63952/) | Magewell Pro Convert 1.2.213 | CSRF – admin account creation | [CWE-352](https://cwe.mitre.org/data/definitions/352.html) | 5.7 Medium | 2025-11-24 |
| [CVE-2025-11750](CVE-2025-11750/) | langgenius Dify 1.6.0 | User enumeration – login API | [CWE-203](https://cwe.mitre.org/data/definitions/203.html) | 5.3 Medium | 2025-10-22 |

<sub>CVSS scores are the v3.1 base scores published on NVD. The vendors may have scored these differently.</sub>

## Research focus

- **Embedded and IoT web interfaces:** broadcast, audio-over-IP and video-encoding appliances
- **Web application security:** injection, XSS, CSRF, authentication and authorization flaws
- **AI / LLM platforms:** authentication logic and API exposure in LLM application frameworks

## Repository layout

```
CVE-YYYY-NNNNN/
├── README.md      # full advisory
└── images/        # redacted evidence (where available)
```

## Disclosure policy

Every issue here was reported to the vendor, or through a coordinated platform such as [huntr](https://huntr.com), before it was published. Proofs of concept are kept as small as possible (for example `alert()` payloads) and only show that the flaw exists. Network addresses, MAC addresses and other identifying details have been removed from all evidence.

## Credits

Some of these findings were joint work with **Mohamed Shahat** ([@shiky8](https://github.com/shiky8)). Credit is listed in each advisory.

## Disclaimer

This material is published for defensive and educational purposes, so that vendors, administrators and researchers can understand and fix these issues. Only test systems you own or have written permission to assess. The author accepts no liability for misuse.
