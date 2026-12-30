# Threat Intelligence Reports

Cyber Threat Intelligence (CTI) & OSINT investigation reports by **Johannes Raymond**, featuring IOC enrichment, infrastructure analysis, and MITRE ATT&CK mappings.

## Reports

| Date | Report | Summary |
| --- | --- | --- |
| 2026-12-30 | [Multi-Source IOC Enrichment Validation](multi-source-ioc-enrichment-validation.md) | Cross-source enrichment of 6 malicious hashes, domains, and IPs validating hiderox verdict tuning |
| 2026-12-23 | [Hajime IoT Botnet Analysis](hajime-iot-botnet-analysis.md) | Active Hajime ELF payload hosting on a compromised Italian residential IP; 51 VirusTotal detections, abuse notification dispatched |
| 2026-12-22 | [DEV#POPPER / PolinRider Analysis](devpopper-polinrider-analysis.md) | Malicious GitHub repository hosting a Stage-1 loader (`init`) linked to the DEV#POPPER / PolinRider campaign |

## Methodology

- IOC capture from public feeds (URLhaus, ThreatFox)
- Enrichment and cross-source validation with [hiderox](https://github.com/YohanRen/hiderox), VirusTotal, AbuseIPDB, and AlienVault OTX
- MITRE ATT&CK mapping, defanged IOCs, and actionable detection recommendations
- Abuse notification to hosting providers where applicable

## Author

Johannes Raymond — CTI / OSINT analyst
