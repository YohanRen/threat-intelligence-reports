# Threat Intelligence Reports

TLP:CLEAR threat intelligence reports on live malware
infrastructure, IoT botnets and supply-chain campaigns.

Reports are based on multi-source IOC enrichment and
validation using VirusTotal, AbuseIPDB, ThreatFox,
AlienVault OTX and abuse.ch URLhaus.

## Areas of Focus

- IOC enrichment and validation
- Malware infrastructure analysis
- OSINT and threat tracking
- MITRE ATT&CK mapping
- Threat intelligence reporting
- Mitigation recommendations

## Reports

| Date | Report | Focus |
| --- | --- | --- |
| 2026-12-22 | [DEV#POPPER / PolinRider](devpopper-polinrider-analysis.md) | Supply-chain payload, blockchain dead-drop C2 |
| 2026-12-23 | [Hajime IoT Botnet](hajime-iot-botnet-analysis.md) | Botnet distribution infrastructure |
| 2026-12-30 | [Multi-Source IOC Validation](multi-source-ioc-enrichment-validation.md) | Mozi, VShell, ARTEX, IClickFix and related activity |

## Methodology

- IOCs sourced from abuse.ch URLhaus and ThreatFox
- Enrichment across VirusTotal, AbuseIPDB, AlienVault OTX,
  Shodan, URLScan.io and WHOIS
- Adversary behaviour mapped to MITRE ATT&CK
- Network IOCs defanged
- Original reporters credited in each report

## Related Tooling

- [Hiderox](https://github.com/YohanRen/hiderox) -
  multi-source IOC enrichment CLI used during investigations

## Scope and Disclaimer

These reports are produced for defensive cybersecurity
research, threat intelligence development and educational
purposes.

Findings reflect observations made during the stated
investigation periods. IOC reputation, infrastructure
associations and threat classifications may change over time.

Campaign attribution and threat assessments are based on
available evidence and should be interpreted within the
limitations documented in each report.
