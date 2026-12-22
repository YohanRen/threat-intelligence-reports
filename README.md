# threat-intelligence-reports
Cyber Threat Intelligence (CTI) &amp; OSINT investigation reports featuring IOC enrichment, infrastructure analysis, and MITRE ATT&amp;CK mappings.
# Threat Intelligence Report: DEV#POPPER / PolinRider Malicious GitHub Repository Hosting Stage-1 Loader (`init`)
**Date:** 2026-12-22 | **Author:** Johannes Raymond (@YohanRen) | **TLP:** TLP:CLEAR

## 1. Executive Summary
* **Threat Type:** Software Supply-Chain Attack / Malicious Coding Assessment (DEV#POPPER & PolinRider)
* **Target Sector:** Software Developers, Web3/Crypto Engineers, and Open-Source Contributors
* **Key Takeaway:** Threat actors linked to the ongoing **DEV#POPPER / PolinRider** campaign (tracked as DPRK-linked "Contagious Interview" activity) staged an extensionless JavaScript loader named `init` inside a public GitHub repository (`YEL-59/react_playground`). When victims clone and execute the deceptive React project, the `init` payload decodes hidden transaction data (TxDataHiding / EtherHiding) to retrieve active Command & Control (C2) servers and deploy credential-stealing backdoors.

## 2. Technical Analysis & Infrastructure
* **Initial Vector:** Social engineering via fraudulent technical interviews or poisoned open-source repositories. Victims are lured into downloading or running a seemingly benign React project (`react_playground`) containing an extensionless `init` script hidden inside nested subdirectories (`LAVEL_1/FARWAYS/init`).
* **Hosting & Delivery Infrastructure:**
  * **Abused Hosting Platform:** `raw.githubusercontent.com` (GitHub Raw Content CDN)
  * **Repository Path:** `YEL-59/react_playground/refs/heads/main/LAVEL_1/FARWAYS/init`
  * **First Observed Active:** `2026-12-22 16:12:05 UTC`
  * **URLhaus Status at Discovery:** Online (Actively serving payload; blocked by URLhaus blocklist, not yet flagged by major DNS resolvers including Quad9, Cloudflare, and AdGuard at time of capture)
* **Multi-Source IOC Enrichment Findings:**
  * **VirusTotal:** Flagged as **Malicious by 8 security engines** (`8 malicious / 0 suspicious / 0 harmless`) shortly after initial upload.
  * **ThreatFox & AlienVault OTX:** `0` pulses/records at time of triage, confirming this is an emerging, newly staged payload not yet widely indexed across secondary feeds.
* **Campaign Behavior (DEV#POPPER / PolinRider & TxDataHiding):**
  * **Blockchain Dead-Drop Resolver (TxDataHiding):** Rather than hardcoding static C2 IP addresses that defenders can easily block, the PolinRider JavaScript loader queries public blockchain transactions (such as Ethereum or TRON) to dynamically decode active C2 server addresses.
  * **Targeted Data:** Subsequent Node.js and Python payloads modify local developer environments (such as VS Code, Cursor, and npm) for persistence and exfiltrate browser passwords, `.env` API keys, SSH credentials, and cryptocurrency wallet extensions.

## 3. MITRE ATT&CK Mapping
* **T1195.002 (Supply Chain Compromise: Compromise Software Supply Chain):** Hosting trojanized developer project files on GitHub (`react_playground`).
* **T1204.002 (User Execution: Malicious File):** Relying on developers to run the project or trigger build scripts containing the `init` payload.
* **T1027 (Obfuscated Files or Information):** Hiding executable JavaScript code inside an extensionless `init` file and concealing C2 addresses via blockchain transaction data (`TxDataHiding`).
* **T1102.001 (Web Service: Dead Drop Resolver):** Using public blockchain RPC endpoints to resolve dynamic C2 infrastructure.
* **T1552.001 (Unsecured Credentials: Credentials In Files):** Harvesting developer environment variables (`.env`), GitHub tokens, and local wallet stores.

## 4. Indicators of Compromise (IOCs)
*(Note: All network indicators are defanged using `[.]` and `hxxps` to prevent accidental execution.)*

* **Malicious Payload URL:**
  * `hxxps://raw[.]githubusercontent[.]com/YEL-59/react_playground/refs/heads/main/LAVEL_1/FARWAYS/init`
* **Abused Host / Repository:**
  * `raw[.]githubusercontent[.]com`
  * GitHub Repository: `YEL-59/react_playground`
* **File Artifacts:**
  * Filename: `init` (Extensionless text/JavaScript loader)
  * SHA-256: `c244cea87bd01b14056c8bc975416a49c2c502a047ec9696bcf2f6971f623dec`

## 5. Defensive Recommendations
* **Developer & Endpoint Hygiene:** Never clone or run coding assessments, npm packages, or unfamiliar GitHub repositories (`YEL-59/react_playground`) on a primary work machine containing production `.env` secrets, SSH keys, or crypto wallets. Use an isolated virtual machine or container.
* **File & Hash Detection:** Scan local developer directories and CI/CD pipelines for the SHA-256 hash `c244cea87bd01b14056c8bc975416a49c2c502a047ec9696bcf2f6971f623dec` and suspicious extensionless `init` files inside frontend project folders.
* **Network Monitoring:** Alert on outbound connections from `node.exe` or VS Code processes to `githubusercontent.com` or unapproved public blockchain RPC endpoints.

## 6. Reference Sources
* **Primary Telemetry:** [abuse.ch URLhaus Entry #4265510](https://abuse.ch) (Reported by `wristhulk` on `2026-12-22 16:12:05 UTC`)
* **Multi-Source Enrichment:** VirusTotal, ThreatFox, and AlienVault OTX API lookups via custom Python IOC triage script (`hiderox.py`)
* **Campaign Context:** [Abnormal AI — PolinRider: Malicious Coding Assignments Steal Developer Secrets](https://abnormal.ai) & [eSentire — DEV#POPPER RAT Analysis](https://esentire.com)
