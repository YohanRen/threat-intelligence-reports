# Threat Intelligence Report: DEV#POPPER / PolinRider – Malicious GitHub Repository

**Date:** 2026-12-22 | **Author:** Johannes Raymond | **TLP:** TLP:CLEAR

## 1. Executive Summary

This investigation examined a suspicious extensionless JavaScript loader named `init` hosted in the public GitHub repository `YEL-59/react_playground`.

The payload was identified through URLhaus and enriched using VirusTotal, ThreatFox and AlienVault OTX through Hiderox.

VirusTotal returned 8 malicious detections while ThreatFox and AlienVault OTX returned no matching records at the time of analysis.

The repository was investigated in the context of the DEV#POPPER / PolinRider campaign which external security research associates with developer-targeting malware and credential theft.

**Key Finding:** The identified payload presents a potential risk to developers executing untrusted repositories. Its specific relationship with the wider campaign requires further technical corroboration.

## 2. Technical Analysis

**Payload Location:**
`YEL-59/react_playground/LAVEL_1/FARWAYS/init`

**Hosting Infrastructure:** GitHub Raw Content CDN.

**Observed URL:**
`hxxps://raw[.]githubusercontent[.]com/YEL-59/react_playground/refs/heads/main/LAVEL_1/FARWAYS/init`

**First Observed Active:** 2026-12-22 16:12:05 UTC (URLhaus record).

**IOC Enrichment Results:**

| Source | Result |
|---|---|
| VirusTotal | 8 malicious detections |
| ThreatFox | No matching records |
| AlienVault OTX | No matching records |
| URLhaus | Online at discovery |

External reporting on DEV#POPPER / PolinRider describes developer credential theft, malicious coding projects and blockchain-based command-and-control resolution through techniques associated with TxDataHiding / EtherHiding.

These campaign behaviours provide investigative context but have not all been independently confirmed in the specific `init` payload.

## 3. MITRE ATT&CK Mapping

| Technique | Relevance |
|---|---|
| T1195.002 – Compromise Software Supply Chain | Potentially relevant to the malicious project distribution. |
| T1204.002 – Malicious File | Applicable if execution depends on victim interaction. |
| T1027 – Obfuscated Files or Information | Requires direct evidence of obfuscation. |
| T1102.001 – Dead Drop Resolver | Relevant to externally reported blockchain-based C2 resolution. |
| T1552.001 – Credentials In Files | Relevant to reported developer credential harvesting. |

## 4. Indicators of Compromise

**Malicious URL:**
`hxxps://raw[.]githubusercontent[.]com/YEL-59/react_playground/refs/heads/main/LAVEL_1/FARWAYS/init`

**Repository:** `YEL-59/react_playground`

**Hosting Domain:** `raw[.]githubusercontent[.]com`

**Filename:** `init`

**SHA-256:**
`c244cea87bd01b14056c8bc975416a49c2c502a047ec9696bcf2f6971f623dec`

## 5. Defensive Recommendations

- Avoid executing unfamiliar GitHub repositories or coding assessment projects on primary workstations.
- Use isolated virtual machines or containers for suspicious projects.
- Protect `.env` files, SSH keys, development tokens and cryptocurrency credentials.
- Monitor suspicious extensionless files and unexpected outbound connections from development applications.
- Use the documented file hash and precise malicious repository path for targeted detection rather than blocking legitimate GitHub infrastructure wholesale.

## 6. Intelligence Assessment and Limitations

The URLhaus listing and VirusTotal detections support treating the identified payload as potentially malicious.

However the specific loader's complete execution behaviour and campaign attribution require additional corroboration through static analysis, repository history and comparison with independently documented campaign indicators.

ThreatFox and OTX returned no matching records at the time of enrichment; this does not establish that the payload was previously unknown.

## 7. Reference Sources

- abuse.ch URLhaus – Entry #4265510.
- VirusTotal – IOC enrichment results.
- ThreatFox – IOC lookup.
- AlienVault OTX – IOC lookup.
- Abnormal AI – PolinRider campaign research.
- eSentire – DEV#POPPER threat research.
- MITRE ATT&CK – https://attack.mitre.org/

*Note: Add direct source URLs and retrieval timestamps before publication.*

**Analyst:** Johannes Raymond  
**Focus:** CTI | OSINT | IOC Analysis | Security Research
