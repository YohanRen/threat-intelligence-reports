# Threat Intelligence Report: Hajime IoT Botnet Malware Distribution (`elf.hajime`)

**Date:** 2026-12-23 | **Author:** Johannes Raymond | **TLP:** TLP:CLEAR

## 1. Executive Summary

This investigation examined an active malware distribution endpoint serving an ARM-compiled ELF binary identified as `elf.hajime` associated with the Hajime IoT botnet.

The payload was identified through URLhaus and enriched using Hiderox, VirusTotal, ThreatFox and AlienVault OTX.

Enrichment returned 51 malicious VirusTotal detections, one matching ThreatFox record identifying `elf.hajime` and 50 associated AlienVault OTX pulses.

An abuse notification was also dispatched to the hosting provider following identification of the distribution endpoint.

**Key Finding:** The infrastructure was serving a payload associated with Hajime malware distribution presenting a potential risk to exposed Linux-based IoT devices.

## 2. Technical Analysis

**Malicious Payload URL:**
`hxxp://2[.]193[.]36[.]226:30263/.i`

**Host IP:** `2[.]193[.]36[.]226`

**Port:** TCP/30263

**Payload:** `.i` (ARM ELF binary)

**First Observed Active:** 2026-12-23 19:48:16 UTC.

**Abuse Notification:** Dispatched at 19:49:18 UTC to the hosting provider's abuse contact.

### Multi-Source IOC Enrichment

| Source | Result |
|---|---|
| VirusTotal | 51 malicious detections |
| ThreatFox | 1 record – `elf.hajime` |
| AlienVault OTX | 50 associated threat pulses |
| URLhaus | Active at discovery |

Hajime is a peer-to-peer IoT worm associated with the compromise of exposed embedded Linux devices. Unlike conventional centralised botnets it uses a distributed P2P architecture for communication and configuration distribution.

The identified IP represents a payload distribution endpoint and should not automatically be classified as Hajime's central command-and-control server.

## 3. MITRE ATT&CK Mapping

| Technique | Relevance |
|---|---|
| T1110 – Brute Force | Relevant to documented credential-guessing behaviour during IoT propagation. |
| T1105 – Ingress Tool Transfer | Downloading the identified malware payload. |
| T1564.001 – Hidden Files and Directories | Potentially relevant to the dot-prefixed payload filename. |
| T1071.001 – Web Protocols | HTTP-based payload delivery as observed. |

## 4. Indicators of Compromise

**Payload URL:**
`hxxp://2[.]193[.]36[.]226:30263/.i`

**IP Address:** `2[.]193[.]36[.]226`

**Port:** `30263/TCP`

**Filename:** `.i`

**Malware Family:** `elf.hajime`

**SHA-256:**
`a04ac6d98ad989312783d4fe3456c53730b212c79a426fb215708b6c6daa3de3`

## 5. Defensive Recommendations

- Disable unnecessary Telnet services on routers, cameras and embedded Linux devices.
- Enforce strong authentication and update vulnerable IoT firmware.
- Monitor suspicious outbound connections and unexpected payload downloads.
- Hunt for the documented SHA-256 hash and suspicious dot-prefixed executables.
- Apply time-limited blocking of the identified IP and port where appropriate with periodic reassessment to account for possible IP reassignment.

## 6. Operational Response and Intelligence Limitations

An abuse notification was dispatched to the hosting provider following identification of the distribution endpoint.

The investigation documented the notification but does not establish successful remediation or takedown.

The IP address was associated with a Telecom Italia network range according to the available infrastructure information. Network ownership does not establish threat actor identity.

Enrichment results reflect observations at the time of querying. OTX pulses may contain overlapping intelligence and should not be interpreted as 50 independent confirmations.

## 7. Reference Sources

- abuse.ch URLhaus – Entry #4277553.
- VirusTotal – IOC enrichment results.
- ThreatFox – `elf.hajime` record.
- AlienVault OTX – Associated threat pulses.
- MITRE ATT&CK – https://attack.mitre.org/

*Note: Add direct source URLs, record identifiers and retrieval timestamps before publication.*

**Analyst:** Johannes Raymond  
**Focus:** CTI | OSINT | IOC Analysis | IoT Threat Research
