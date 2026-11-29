# REMnux Basics - [11-29-2026]

## What This Covers

This topic introduces REMnux, a Linux distribution designed for analysing potentially malicious files, documents, and memory images. It provides an environment with several malware-analysis tools already installed. The main areas covered are analysing malicious Office documents with oledump.py, using INetSim to simulate network services, and preparing memory evidence for further investigation with Volatility and strings.

## Key Concepts

- **REMnux:** A specialised Linux distribution that includes tools for malware analysis and digital forensics. It provides a dedicated environment for examining suspicious files and investigating malware-related evidence.
- **oledump.py:** A Python tool used to analyse OLE2 files, also known as Structured Storage or Compound File Binary Format. It can identify data streams inside documents and help locate embedded VBA macros.
- **OLE2 Data Streams:** OLE2 files can contain multiple streams. oledump.py lists these streams and assigns them identifiers. A capital `M` indicates a stream containing a VBA macro.
- **VBA Macro Analysis:** Malicious Office documents may contain macros that execute commands when a document is opened. Decompressing the VBA code makes it easier to inspect its contents.
- **Obfuscated Scripts:** Malware may hide commands by inserting unnecessary characters into strings. Removing those characters can reveal the actual commands and help an analyst understand the script.
- **PowerShell Behaviour:** Suspicious scripts may use hidden execution, bypass execution policies, download files using `Invoke-WebRequest`, and execute downloaded files using `Start-Process`.
- **INetSim:** Internet Services Simulation Suite. It simulates common internet services in a controlled environment so analysts can observe how potentially malicious software communicates without connecting to real external services.
- **Network Simulation:** INetSim can record connection details such as the protocol, HTTP method, requested URL, and simulated file returned. These records help understand network activity.
- **Memory Forensics:** Memory images can contain information about running processes, loaded DLLs, command-line arguments, and files that may be useful during an investigation.
- **Volatility 3:** A memory-forensics framework used to examine memory captures through different plugins.
  - `PsTree` – Displays processes in a tree based on parent process IDs.
  - `PsList` – Lists active processes found in the memory image.
  - `CmdLine` – Displays process command-line arguments.
  - `FileScan` – Scans memory for file objects.
  - `DllList` – Lists DLLs loaded by processes.
  - `PsScan` – Scans memory for process structures.
  - `Malfind` – Identifies memory regions that may contain injected code.
- **Evidence Preprocessing:** Running analysis tools in advance and saving their results to files makes it easier for investigators to search and examine evidence later.
- **Linux strings Utility:** Extracts readable strings from files and memory images. It can extract standard ASCII strings as well as 16-bit little-endian and big-endian strings.

## Commands/Tools Used

### Analysing Office Documents with oledump.py

```bash
# List the data streams inside an Office document
oledump.py agenttesla.xlsm

# Examine a particular data stream
oledump.py agenttesla.xlsm -s 4

# Decompress and display embedded VBA macros
oledump.py agenttesla.xlsm -s 4 --vbadecompress
```

### INetSim Configuration and Execution

```bash
# Edit the INetSim configuration file
sudo nano /etc/inetsim/inetsim.conf

# Check the configured DNS default IP
cat /etc/inetsim/inetsim.conf | grep dns_default_ip

# Start INetSim
sudo inetsim
```

### Testing the Simulated Network

```bash
# Request a file from the simulated HTTPS service
sudo wget https://MACHINE_IP/second_payload.zip --no-check-certificate

# Stop INetSim using Ctrl+C in its running terminal

# Read the generated connection report
sudo cat /var/log/inetsim/report/report.<SESSION_ID>.txt
```

### Memory Analysis with Volatility 3

```bash
# Display the process tree
vol3 -f wcry.mem windows.pstree.PsTree

# List processes
vol3 -f wcry.mem windows.pslist.PsList

# Display process command-line arguments
vol3 -f wcry.mem windows.cmdline.CmdLine

# Scan for file objects
vol3 -f wcry.mem windows.filescan.FileScan

# List loaded DLLs
vol3 -f wcry.mem windows.dlllist.DllList

# Scan for processes
vol3 -f wcry.mem windows.psscan.PsScan

# Identify memory regions that may contain injected code
vol3 -f wcry.mem windows.malfind.Malfind
```

### Preprocessing Memory Evidence

```bash
# Run multiple Volatility plugins and save each result separately
for plugin in windows.malfind.Malfind windows.psscan.PsScan windows.pstree.PsTree windows.pslist.PsList windows.cmdline.CmdLine windows.filescan.FileScan windows.dlllist.DllList; do vol3 -q -f wcry.mem $plugin > wcry.$plugin.txt; done
```

### Extracting Strings from a Memory Image

```bash
# Extract ASCII strings
strings wcry.mem > wcry.strings.ascii.txt

# Extract 16-bit little-endian strings
strings -e l wcry.mem > wcry.strings.unicode_little_endian.txt

# Extract 16-bit big-endian strings
strings -e b wcry.mem > wcry.strings.unicode_big_endian.txt
```

## What I Learned

I learned that REMnux brings several useful malware-analysis tools together in one environment. One of the important things I understood was how a seemingly normal Office document can contain embedded macros that execute hidden commands.

Using oledump.py, I learned how to identify streams inside an Office document, recognise the stream containing a macro, and make the VBA code more readable. Looking at the script also helped me understand how attackers can hide PowerShell commands by inserting extra characters and how those commands can download and execute another file.

I also learned why network simulation is useful during malware analysis. INetSim provides fake internet services and records connection activity, allowing analysts to observe requested URLs and HTTP methods without relying on real external services.

The memory-forensics section helped me understand how Volatility plugins provide different views of a memory image. Process trees, command-line arguments, DLL lists, file objects, and possible injected memory regions can all provide useful investigation clues. Finally, I learned why analysts preprocess memory evidence and save the output of Volatility and strings into separate files before carrying out a deeper investigation.

These tools serve different purposes, but together they provide a useful starting point for examining suspicious documents, understanding network behaviour, and investigating memory evidence.
