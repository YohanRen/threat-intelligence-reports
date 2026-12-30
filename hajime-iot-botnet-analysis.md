# Threat Intelligence Report: Hajime IoT Botnet Malware Distribution (`elf.hajime`)
**Date:** 2026-12-23 | **Author:** Johannes Raymond | **TLP:** TLP:CLEAR

## 1. Executive Summary
* **Threat Type:** IoT Botnet Malware Distribution (`elf.hajime` — ARM ELF Binary)
* **Target Sector:** Exposed Linux/ARM Internet of Things (IoT) Devices & Home/Enterprise Routers
* **Key Takeaway:** An active malware distribution endpoint (`hxxp://2[.]193[.]36[.]226:30263/.i`) was captured serving an ARM-compiled ELF payload identified as **Hajime** (`elf.hajime`). Multi-source enrichment confirms widespread malicious consensus across **51 VirusTotal engines**, **ThreatFox**, and **50 AlienVault OTX threat pulses**, indicating persistent automated Telnet/SSH scanning and botnet propagation.

## 2. Technical Analysis & Infrastructure
* **Initial Vector:** Automated scanning and brute-force exploitation of exposed Telnet/SSH services on vulnerable ARM-based IoT devices. Once compromised, the device executes a dropper command to fetch the hidden stage-1 binary (`/.i`) over a non-standard high TCP port (`30263`).
* **Hosting & Delivery Infrastructure:**
  * **Malicious URL:** `hxxp://2[.]193[.]36[.]226:30263/.i`
  * **Host IP Address:** `2[.]193[.]36[.]226` (Telecom Italia network range, per abuse notification telemetry)
  * **Listening Port:** `TCP/30263`
  * **First Observed Active:** `2026-12-23 19:48:16 UTC` (Captured via honeypot telemetry; abuse notification dispatched to `abuse[@]telecomitalia[.]it` at `19:49:18 UTC`)
* **Multi-Source IOC Enrichment Findings (`hiderox.py`):**
  * **VirusTotal:** Flagged as **Malicious by 51 security engines** (`51 malicious / 0 suspicious / 0 harmless`).
  * **ThreatFox:** Positive match (`1 record`) classifying the payload under malware family **`elf.hajime`** (`Threat: payload`).
  * **AlienVault OTX:** Associated with **50 threat pulses**, including global T-Pot honeypot telemetry tracking recurring IoT botnet campaigns.
* **Malware Behavior (`elf.hajime`):**
  * Hajime is a peer-to-peer (P2P) IoT worm targeting embedded Linux architectures (such as ARM). Unlike centralized Mirai variants, Hajime uses a distributed BitTorrent DHT-like overlay network to receive signed configuration updates and restricts access to vulnerable Telnet ports after infection while expanding its P2P botnet mesh.

## 3. MITRE ATT&CK Mapping
* **T1110 (Brute Force):** Scanning and compromising exposed Telnet/SSH interfaces on IoT devices.
* **T1105 (Ingress Tool Transfer):** Downloading the hidden ARM ELF binary (`/.i`) from `2[.]193[.]36[.]226:30263`.
* **T1564.001 (Hide Artifacts: Hidden Files and Directories):** Naming the dropped Linux executable with a leading dot (`.i`) to evade basic `ls` directory listings.
* **T1071.001 (Application Layer Protocol: Web Protocols):** Retrieving stage-1 malware payloads over HTTP on high port `30263`.

## 4. Indicators of Compromise (IOCs)
*(Note: All network indicators are defanged using `[.]` and `hxxp` to prevent accidental execution.)*

* **Malicious Payload URL:**
  * `hxxp://2[.]193[.]36[.]226:30263/.i`
* **Payload Hosting IP (Hajime uses P2P, no central C2):**
  * `2[.]193[.]36[.]226` (Port `30263`)
* **File Artifacts:**
  * Filename: `.i` (ARM ELF Executable — `elf.hajime`)
  * SHA-256: `a04ac6d98ad989312783d4fe3456c53730b212c79a426fb215708b6c6daa3de3`

## 5. Defensive Recommendations
* **Network & Perimeter Blocking:** Block inbound and outbound traffic to IP `2[.]193[.]36[.]226` (specifically `TCP/30263`) at perimeter firewalls and intrusion prevention systems (IPS). Note: residential IP, apply block with expiry and review date in case of reassignment or cleanup.
* **IoT & Router Hardening:** Disable legacy Telnet services (`TCP/23`) on all edge routers, cameras, and embedded Linux devices; enforce strong SSH key authentication and apply vendor firmware updates.
* **Endpoint Threat Hunting:** Hunt across Linux/IoT hosts for hidden dot-prefixed binaries (`/.i`) in `/tmp` or `/var/run` and alert on file hash `a04ac6d98ad989312783d4fe3456c53730b212c79a426fb215708b6c6daa3de3`.

## 6. Reference Sources
* **Primary Telemetry:** [abuse.ch URLhaus Entry #4277553](https://abuse.ch) (Reported by `ishmaildev` on `2026-12-23 19:48:16 UTC`)
* **Multi-Source Enrichment:** VirusTotal (`51/0`), ThreatFox (`elf.hajime`), and AlienVault OTX (`50 pulses`) API lookups via custom Python CLI triage tool (`hiderox.py`)
