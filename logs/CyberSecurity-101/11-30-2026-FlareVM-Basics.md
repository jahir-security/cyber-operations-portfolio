# FlareVM Basics - [11-30-2026]

## What This Covers

This room introduces FlareVM, a Windows environment containing tools for malware analysis, reverse engineering, and digital forensics. The main focus is understanding how to investigate suspicious files using static analysis and how to observe process and network activity using Windows tools.

## Key Concepts

- **FlareVM:** A collection of specialised tools used for malware analysis, reverse engineering, and incident response. The lab provides an isolated Windows environment containing potentially malicious samples.
- **Static Analysis:** Examining a file without executing it. It helps gather information such as file hashes, metadata, imported functions, and suspicious characteristics.
- **Dynamic Analysis:** Observing a program while it is running to understand its behaviour, including the processes it creates and the network connections it makes.
- **PEStudio:** Used for static analysis of Windows executable files. It provides information such as file hashes, entropy, metadata, imported functions, and other indicators that can help identify suspicious files.
- **File Hashes:** MD5, SHA-1, and SHA-256 values help identify files and compare them against known samples or threat-intelligence sources.
- **File Metadata:** A file's description and other metadata can be misleading. For example, a suspicious executable may claim to be Windows Registry Editor even though it is located in a user's Downloads folder rather than the legitimate Windows system directory.
- **PE Header and Entropy:** The absence of a Rich Header and unusual entropy values can provide clues about packing or obfuscation, but these indicators alone do not prove that a file is malicious.
- **Import Address Table (IAT):** Contains information about the functions imported by an executable. Examining imported functions can provide clues about what the program may do.
  - `set_UseShellExecute` – Allows a program to use the operating system shell to start another process.
  - `RijndaelManaged`, `CryptoStream`, `CipherMode`, and `CreateDecryptor` – Indicate the use of cryptographic functionality, including AES-related operations.
- **FLOSS:** Extracts strings from binaries and can help reveal obfuscated strings that ordinary string extraction may miss. Its .NET string deobfuscation support is limited, as shown by the warning during the `windows.exe` analysis.
- **Process Explorer:** Displays running processes, their parent-child relationships, loaded DLLs, and network connections. This helps identify which process started another process and where it communicates.
- **Process Monitor (Procmon):** Records real-time file system, registry, and process/thread activity. Filters help narrow down events related to a particular process.
- **HxD:** A hex editor used to inspect the raw hexadecimal and ASCII representation of files. The `MZ` signature (`4D 5A`) is commonly found at the beginning of Windows PE executables.
- **CFF Explorer:** Used to inspect Portable Executable files, including their headers and file hashes.
- **Wireshark:** Used to inspect captured network traffic, including protocols, source and destination addresses, and packet details.

## Commands/Tools Used

### FLOSS

```powershell
# Extract strings from a suspicious executable
FLOSS.exe .\windows.exe > windows.txt

# Analyse another executable
floss .\cobaltstrike.exe
```

### Process Monitor

```text
Ctrl + L
```

Used to open the filter configuration in Procmon. A process-name filter can then be configured to include events related to a specific executable, such as `cobalt`.

### Tools Used for Investigation

- **PEStudio:** Examined executable metadata, hashes, entropy, imported functions, and other PE information.
- **FLOSS:** Extracted strings from executable files.
- **Process Explorer:** Examined process relationships and network connections.
- **Process Monitor:** Filtered and examined activity associated with a specific process.
- **CFF Explorer:** Inspected file hashes and PE header information.
- **HxD:** Examined raw file contents in hexadecimal and ASCII.
- **Wireshark:** Examined network packet details.

## What I Learned

I learned that investigating a suspicious executable should start with collecting information about the file rather than immediately executing it. PEStudio helped me understand how hashes, metadata, entropy, and imported functions can provide useful clues. I also learned that a file can pretend to be a legitimate Windows component, so its location and other properties need to be checked instead of trusting its description.

Looking at the imported functions helped me understand how an executable's capabilities can sometimes be identified before execution. For example, shell execution and cryptographic functions can give clues about what the program might do. However, these functions alone do not confirm malicious activity.

I also learned how FLOSS can extract strings from binaries and why its output needs to be interpreted carefully. During the `windows.exe` analysis, it reported that .NET string deobfuscation was not supported, which showed me that a tool's limitations matter when interpreting results.

The most useful part was understanding how Process Explorer and Procmon can work together. Process Explorer helped identify the parent process and inspect network connections, while Procmon allowed the activity to be filtered and examined independently. In the `cobaltstrike.exe` example, the investigation identified `explorer.exe` as its parent process and confirmed a connection to `47[.]120[.]46[.]210`.

Overall, I learned that malware investigation involves combining different sources of evidence. Static analysis provides an initial understanding of a file, while process and network monitoring help verify its behaviour. Findings should be cross-checked rather than relying on a single tool.
