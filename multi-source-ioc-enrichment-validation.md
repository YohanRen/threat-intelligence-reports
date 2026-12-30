# Multi-Source IOC Enrichment Validation

**Date:** 2026-12-30  
**Analyst:** Johannes Raymond  
**Tool:** [hiderox](https://github.com/YohanRen/hiderox)

## Executive Summary

Six indicators (2 hashes, 2 domains, 2 IPs) were enriched across VirusTotal, ThreatFox, AlienVault OTX, AbuseIPDB, and Shodan. All six returned a `MALICIOUS` verdict. This batch validated hiderox verdict tuning, including escalation of high-confidence ThreatFox botnet command-and-control matches.

## Indicators

| IOC | Type | VT Malicious | ThreatFox | OTX Pulses | Abuse Score | Shodan Vulns | Tor | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `4293c1d8574dc87c58360d6bac3daa182f64f7785c9d41da5e0741d2b1817fc7` | hash | 51 | 100 | 50 | 0 | 0 | False | MALICIOUS |
| `4a8189688dba9dec8a2903f325a685f2a5cd5e8194cad786c3afc251cada8742` | hash | 5 | 50 | 0 | 0 | 0 | False | MALICIOUS |
| `106[.]75[.]239[.]246` | ip | 0 | 80 | 1 | 0 | 0 | False | MALICIOUS |
| `grairdoara[.]pro` | domain | 4 | 90 | 0 | 0 | 0 | False | MALICIOUS |
| `themestatic[.]com` | domain | 2 | 90 | 0 | 0 | 0 | False | MALICIOUS |
| `47[.]245[.]122[.]2` | ip | 1 | 80 | 0 | 0 | 0 | False | MALICIOUS |

## Key Findings

- All 6 indicators classified `MALICIOUS`.
- The lead hash showed 51 VirusTotal detections, ThreatFox confidence 100, and 50 OTX pulses: strong cross-source agreement.
- Network indicators relied more heavily on ThreatFox confidence (80-90) where VirusTotal detections were low, showing why single-source scoring under-classifies live infrastructure.
- No indicator was a Tor exit node and no Shodan vulnerabilities were recorded in this batch.

- Reporter attribution identified the malware families behind all 6 IOCs: Mozi and CoinMiner payloads, VShell and ARTEX botnet C2, an IClickFix delivery domain, and a Magecart-style loader domain.
- Two IOCs were active botnet command-and-control endpoints (`106[.]75[.]239[.]246:8084` VShell, `47[.]245[.]122[.]2:8787` ARTEX), both reported by fe80_network with confidence 100.
- The two delivery domains (`grairdoara[.]pro`, `themestatic[.]com`) were reported by Serge_stu, showing how one reporter can surface related payload-delivery infrastructure.

## MITRE ATT&CK

| Tactic | Technique |
| --- | --- |
| Command and Control | T1071 Application Layer Protocol |
| Command and Control | T1105 Ingress Tool Transfer |
| Execution | T1204 User Execution |

## Recommendations

- Block the listed IPs and domains at perimeter and DNS layers.
- Hunt endpoints and logs for both hashes and for connections to the listed infrastructure.
- Alert on future ThreatFox `botnet_cc` matches at 80% confidence or higher.

## Methodology

IOCs were enriched with hiderox using VirusTotal, ThreatFox, AlienVault OTX, AbuseIPDB, and Shodan. Indicators above are defanged.

## References

- [VirusTotal](https://www.virustotal.com)
- [ThreatFox by abuse.ch](https://threatfox.abuse.ch)
- [AlienVault OTX](https://otx.alienvault.com)
- [AbuseIPDB](https://www.abuseipdb.com)
- [Shodan](https://www.shodan.io)
- [MITRE ATT&CK T1071](https://attack.mitre.org/techniques/T1071/)
- [MITRE ATT&CK T1105](https://attack.mitre.org/techniques/T1105/)
- [hiderox](https://github.com/YohanRen/hiderox)

## Reporter Attribution

| IOC | Malware / Threat | Reporter | Source |
| --- | --- | --- | --- |
| `4293c1d8574dc87c58360d6bac3daa182f64f7785c9d41da5e0741d2b1817fc7` | Mozi | adliwahid | [URLhaus 4400978](https://urlhaus.abuse.ch/url/4400978/) |
| `4a8189688dba9dec8a2903f325a685f2a5cd5e8194cad786c3afc251cada8742` | CoinMiner | NDA0E | [URLhaus 4400295](https://urlhaus.abuse.ch/url/4400295/) |
| `106[.]75[.]239[.]246:8084` | VShell botnet_cc | fe80_network | [ThreatFox 2132892](https://threatfox.abuse.ch/ioc/2132892/) |
| `grairdoara[.]pro` | IClickFix payload_delivery | Serge_stu | [ThreatFox 2132672](https://threatfox.abuse.ch/ioc/2132672/) |
| `themestatic[.]com` | Unknown Loader payload_delivery | Serge_stu | [ThreatFox 2132435](https://threatfox.abuse.ch/ioc/2132435/) |
| `47[.]245[.]122[.]2:8787` | ARTEX botnet_cc | fe80_network | [ThreatFox 2132657](https://threatfox.abuse.ch/ioc/2132657/) |

Original reporter references: [fe80 VShell finding](https://c2.fe80.network/finding/01a2c6ad-e980-77c6-b286-c6a1380bb337), [fe80 ARTEX finding](https://c2.fe80.network/finding/01a2c665-14f8-7cbc-95fb-cb5d2d4fc230).
