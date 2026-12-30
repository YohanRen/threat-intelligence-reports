# Multi-Source IOC Enrichment Validation

**Date:** 2026-12-30  
**Analyst:** Johannes Raymond  
**Tool:** [Hiderox](https://github.com/YohanRen/hiderox)

## Executive Summary

Six indicators (two hashes, two domains and two IP addresses) were enriched using VirusTotal, ThreatFox, AlienVault OTX, AbuseIPDB and Shodan.

Hiderox classified all six as **MALICIOUS**. The results demonstrate how combining reputation data, threat-intelligence records and infrastructure context can help identify malicious indicators that may receive limited VirusTotal detections.

## Key Findings

- All six indicators received MALICIOUS verdicts from Hiderox.
- The lead hash returned 51 VirusTotal detections, a ThreatFox confidence score of 100 and 50 associated OTX pulses.
- Several network indicators had low VirusTotal detection counts but stronger ThreatFox confidence scores (80–90) highlighting the limitations of relying on a single reputation source.
- Reporter attribution associated the indicators with Mozi, CoinMiner, VShell, ARTEX, IClickFix and an unidentified loader.
- Two IP addresses were identified in ThreatFox as botnet command-and-control infrastructure:
    - `106[.]75[.]239[.]246:8084` — VShell
    - `47[.]245[.]122[.]2:8787` — ARTEX
- The two delivery domains were attributed to the same ThreatFox reporter although this alone does not establish that they belong to the same campaign.
- No Shodan vulnerabilities or Tor exit-node matches were returned for the six indicators.

## Indicator Summary

| Indicator | Type | VT Detections | ThreatFox Confidence | OTX Pulses | Verdict |
|---|---|---:|---:|---:|---|
| `4293c1d8574dc87c58360d6bac3daa182f64f7785c9d41da5e0741d2b1817fc7` | Hash | 51 | 100 | 50 | MALICIOUS |
| `4a8189688dba9dec8a2903f325a685f2a5cd5e8194cad786c3afc251cada8742` | Hash | 5 | 50 | 0 | MALICIOUS |
| `106[.]75[.]239[.]246` | IP | 0 | 80 | 1 | MALICIOUS |
| `grairdoara[.]pro` | Domain | 4 | 90 | 0 | MALICIOUS |
| `themestatic[.]com` | Domain | 2 | 90 | 0 | MALICIOUS |
| `47[.]245[.]122[.]2` | IP | 1 | 80 | 0 | MALICIOUS |

## Reporter Attribution

| Indicator | Associated Threat | Reporter | Reference |
|---|---|---|---|
| First hash | Mozi | adliwahid | [URLhaus #4400978](https://urlhaus.abuse.ch/url/4400978/) |
| Second hash | CoinMiner | NDA0E | [URLhaus #4400295](https://urlhaus.abuse.ch/url/4400295/) |
| `106[.]75[.]239[.]246:8084` | VShell botnet C2 | fe80_network | [ThreatFox #2132892](https://threatfox.abuse.ch/ioc/2132892/) |
| `grairdoara[.]pro` | IClickFix payload delivery | Serge_stu | [ThreatFox #2132672](https://threatfox.abuse.ch/ioc/2132672/) |
| `themestatic[.]com` | Unknown loader | Serge_stu | [ThreatFox #2132435](https://threatfox.abuse.ch/ioc/2132435/) |
| `47[.]245[.]122[.]2:8787` | ARTEX botnet C2 | fe80_network | [ThreatFox #2132657](https://threatfox.abuse.ch/ioc/2132657/) |

## Recommendations

- Review and block confirmed malicious indicators at relevant network and DNS controls.
- Search endpoint telemetry and network logs for the listed hashes, domains and IP addresses.
- Investigate ThreatFox `botnet_cc` matches with confidence scores of 80 or higher using additional context before taking action.
- Revalidate infrastructure indicators periodically because malicious infrastructure can change ownership or activity.

## Methodology and Limitations

Indicators were enriched through Hiderox using VirusTotal, ThreatFox, AlienVault OTX, AbuseIPDB and Shodan.

Threat classifications and reporter attributions reflect records returned by these sources at the time of enrichment. OTX pulse counts are associated records not necessarily independent confirmations. Zero Shodan vulnerability results and negative Tor checks do not establish that an indicator is safe.

The batch demonstrates Hiderox's multi-source enrichment and verdict output. Further controlled testing against known benign and malicious indicators would strengthen validation of its verdict-tuning logic.

## References

- [VirusTotal](https://www.virustotal.com)
- [ThreatFox](https://threatfox.abuse.ch)
- [AlienVault OTX](https://otx.alienvault.com)
- [AbuseIPDB](https://www.abuseipdb.com)
- [Shodan](https://www.shodan.io)
- [Hiderox GitHub Repository](https://github.com/YohanRen/hiderox)
- [fe80 VShell finding](https://c2.fe80.network/finding/01a2c6ad-e980-77c6-b286-c6a1380bb337)
- [fe80 ARTEX finding](https://c2.fe80.network/finding/01a2c665-14f8-7cbc-95fb-cb5d2d4fc230)

**TLP:CLEAR**
