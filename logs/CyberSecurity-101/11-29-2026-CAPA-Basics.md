# CAPA Basics - [11-29-2026]

## What This Covers

This topic introduces CAPA, an open-source tool used for static analysis of potentially malicious files. It helps identify what a program may be capable of doing by matching patterns in the file against predefined rules. The focus is on understanding CAPA's output, including malware capabilities, MITRE ATT&CK mappings, MBC behaviours, namespaces, and matched rules.

## Key Concepts

- **Static vs Dynamic Analysis:** Static analysis examines a file without executing it, while dynamic analysis observes its behaviour during execution. CAPA helps identify potential malware capabilities through static analysis.
- **CAPA:** Developed by the Mandiant FLARE team, CAPA analyses executable files such as PE, ELF, .NET modules, and shellcode to identify capabilities like file manipulation, network communication, process creation, and process injection.
- **CAPA Command Options:**
  - `-h` – Displays available command-line options.
  - `-v` – Produces a more detailed report.
  - `-vv` – Produces a very detailed report, including information about matched rule conditions.
  - `-j` – Outputs the results in JSON format.
- **General File Information:** CAPA reports file hashes (MD5, SHA1, SHA256), analysis type, operating system, file format, architecture, and file path.
- **MITRE ATT&CK:** CAPA maps identified capabilities to relevant ATT&CK tactics and techniques. This helps connect technical findings with known attacker behaviours.
- **MAEC (Malware Attribute Enumeration and Characterization):** A structured way to describe and share malware characteristics. CAPA uses values such as:
  - `Launcher` – Indicates behaviour where a file is written to disk and then executed.
  - `Downloader` – Indicates behaviour where downloaded data is written to a file.
- **MBC (Malware Behavior Catalog):** Provides a structured catalogue of malware objectives and behaviours. It helps analysts describe malware activity consistently.
- **MBC Objectives and Behaviours:** Objectives describe the broader purpose of malware activity, while behaviours and micro-behaviours describe more specific actions. Examples include process creation, memory allocation, HTTP communication, file operations, Base64 encoding, and XOR encoding.
- **Namespaces:** CAPA groups its rules into namespaces. The Top-Level Namespace (TLN) identifies a broad category, while the namespace provides a more specific grouping.
  - `anti-analysis` – Rules related to techniques used to evade analysis.
  - `communication` – Network communication-related rules.
  - `data-manipulation` – Data encoding and transformation.
  - `host-interaction` – File, process, and other system interactions.
  - `persistence` – Techniques used to maintain access.
  - `nursery` – A staging area for rules that are not yet fully polished.
- **Capabilities:** A capability represents a rule that matched something in the analysed file. Its name generally corresponds to the matched rule's YAML filename.
- **Rule Matching:** CAPA rules contain conditions that must be satisfied for a match. For example, a rule may look for strings associated with VMware to identify possible virtual-machine detection behaviour.
- **CAPA Web Explorer:** A browser-based interface for exploring detailed JSON results. It makes it easier to inspect matched capabilities, rule conditions, and search or filter large reports.

## Commands/Tools Used

### Running CAPA

```powershell
# Analyse a file using CAPA
capa.exe .\cryptbot.bin

# Display available options
capa.exe -h

# Generate a detailed report
capa.exe -v .\cryptbot.bin

# Generate a very detailed report
capa.exe -vv .\cryptbot.bin

# Generate JSON output with full match details
capa.exe -j -vv .\cryptbot.bin > cryptbot_vv.json
```

### Reading Analysis Results

```powershell
# Read a saved CAPA report
Get-Content .\cryptbot.txt

# Read a very verbose report
Get-Content .\cryptbot_vv.txt
```

### Tools and Files

- **CAPA** – Identifies potential capabilities in executable files.
- **CAPA Web Explorer** – Helps explore and filter CAPA JSON results.
- **cryptbot.bin** – Sample file used for analysis.
- **cryptbot.txt** – Saved CAPA report.
- **cryptbot_vv.json** – JSON output containing detailed rule-match information.
- **CAPA Rules** – YAML-based rules used to identify specific capabilities.

## What I Learned

I learned that static analysis can provide useful information about a suspicious executable without having to run it. CAPA makes this process easier by matching the file against known rules and presenting the results in a structured report.

The most important part for me was understanding how to read those results instead of treating every matched capability as proof of malicious activity. MITRE ATT&CK helps connect the findings to attacker techniques, while MBC provides a more detailed way to describe malware behaviours.

I also understood how CAPA organises its rules using Top-Level Namespaces and smaller namespaces, and how a matched capability relates to its YAML rule. The very verbose output and CAPA Web Explorer are especially useful when I need to understand exactly which conditions caused a rule to match.

Overall, CAPA gives analysts a useful starting point for understanding what a suspicious file may do, but its findings still need to be examined and interpreted as part of a wider investigation.
