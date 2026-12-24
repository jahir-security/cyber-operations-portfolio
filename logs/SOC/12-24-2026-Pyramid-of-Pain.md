# Pyramid of Pain - [12-24-2026]

## What This Covers

This room introduces David Bianco's Pyramid of Pain, a model used in Cyber Threat Intelligence (CTI), threat hunting, and incident response to measure how much effort an adversary has to spend when defenders detect or block different types of indicators—ranging from easily changed file hashes at the bottom to attacker TTPs at the top.

## Key Concepts

* **Pyramid of Pain:** Ranks six types of indicators by how much disruption ("pain") blocking them causes an attacker: Hash Values (Trivial), IP Addresses (Easy), Domain Names (Simple), Network/Host Artifacts (Annoying), Tools (Challenging), and TTPs (Tough).
* **Hash Values (Trivial):** Fixed-length file fingerprints such as MD5 and SHA-256 used in blocklists and lookup tools like VirusTotal and MetaDefender Cloud (OPSWAT). Easy for attackers to evade because modifying even a single byte changes the hash completely.
* **IP Addresses (Easy):** Blocking malicious IPs at the firewall is useful but easy to bypass by rotating servers or using **Fast Flux** (a DNS technique that rapidly cycles multiple compromised proxy IPs behind one domain to hide C2 or phishing infrastructure).
* **Domain Names (Simple):** Slightly harder to rotate due to domain registration and DNS updates. Covers **Punycode attacks** (using Unicode characters to mimic legitimate ASCII domains, such as `adıdas.de` translating to `xn--addas-o4a.de`) and **URL shorteners** (`bit.ly`, `tinyurl.com`, `goo.gl`), which can be previewed safely by appending `+` to the link.
* **Any.run Sandbox Analysis:** Reviewing malware behavior safely through the **HTTP Requests**, **Connections**, and **DNS Requests** tabs to spot callbacks, downloads, and C2 communication.
* **Host Artifacts (Annoying):** Traces left on an endpoint, such as registry changes, dropped executables (e.g., `G_jugk.exe`, `regidle.exe`), and suspicious parent-child process chains (e.g., `WINWORD.EXE` spawning `PowerShell.exe`).
* **Network Artifacts (Annoying):** Traces in network traffic, such as custom **User-Agent** strings (e.g., Emotet), HTTP POST URI patterns, and C2 indicators analyzed in PCAPs using Wireshark, TShark, or Snort.
* **Tools (Challenging):** Attacker utilities like maldocs, backdoors, custom payloads (`Stealer.exe`), and password crackers. Detected using antivirus signatures, **YARA rules**, and **fuzzy hashing** (**SSDeep** / context-triggered piecewise hashing) to match similar files even after minor edits.
* **TTPs — Tactics, Techniques & Procedures (Tough):** Overall adversary behavior mapped to the **MITRE ATT&CK** Matrix (such as detecting Pass-the-Hash via Windows Event Logs). Catching TTPs forces attackers to rebuild their approach or abandon the target.

## Commands/Tools Used

```
# Previewing shortened URLs without visiting the destination:
[http://tinyurl.com/](http://tinyurl.com/)<id>+
[http://bit.ly/](http://bit.ly/)<id>+
[http://goo.gl/](http://goo.gl/)<id>+

# Platforms & References Reviewed: VirusTotal, MetaDefender Cloud (OPSWAT), Any.run, Wireshark/TShark, YARA, SSDeep, MalwareBazaar, Malshare, SOC Prime, and MITRE ATT&CK.

```
# What I Learned
I learned that not all Indicators of Compromise have the same defensive value. Blocking a hash or an IP address is quick, but attackers can bypass those blocks in seconds by appending a byte to a file or switching to a new server or Fast Flux network.

Moving higher up the pyramid—looking at host artifacts like Word spawning PowerShell, network artifacts like unusual User-Agent strings in PCAPs, tool patterns with YARA and fuzzy hashing (SSDeep), and full TTPs in MITRE ATT&CK—makes it much harder for an attacker to adapt. Understanding where an indicator sits on the pyramid helps a SOC analyst focus on detections that actually disrupt an attack instead of only chasing short-lived IOCs.
