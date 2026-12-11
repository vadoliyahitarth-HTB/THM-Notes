Alternate Data Streams (ADS) are ==a feature of the Windows NTFS (New Technology File System) file system that allows a single file to store multiple streams of data alongside the primary, visible content==. [1, 2, 3]

---

## How ADS Works

- Default Stream (`$Data`): Every NTFS file has a main, unnamed stream where the actual content (like text or executable code) lives. [3, 4]
- Alternate Streams: Named streams attached to a file using colon syntax (e.g., `file.txt:stream.txt`). [1]
- Visibility: These extra streams do not show up in standard Windows Explorer directory listings or alter the apparent file size reported by the OS. [5, 6]
- Origin: Originally introduced to maintain compatibility with the Apple Macintosh HFS file system (which separated data forks and resource forks). [7]

---

## Legitimate Uses

- Metadata & Indexing: Storing file summaries, author names, security zone identifiers (e.g., marking a file as downloaded from the internet), or image thumbnails.
- Application Data: Allowing software to save configuration or tracking details directly linked to a specific document. [7, 8]

---

## Security Risks & Abuse

- Malware Hiding: Attackers can hide malicious payloads, scripts, or executables inside an ADS to evade basic antivirus (AV) or Endpoint Detection and Response (EDR) scans. [5, 9]
- Stealthy Data Exfiltration: Storing stolen sensitive data in an alternate stream of a normal-looking file before sending it off the network. [1, 8]
- Command & Control / Execution: Running code directly out of an ADS or exploiting older web server vulnerabilities (like IIS parsing flaws such as `filename.asp::$DATA`). [5]
- Learn more about forensic perspectives at [Malwarebytes Labs](https://www.malwarebytes.com/blog/news/2015/07/introduction-to-alternate-data-streams). [10]

---

## Detection and Management Commands

You can view, inspect, or remove ADS using Windows built-in tools and PowerShell commands: [1, 10]

- List files with streams: `dir /r` in the Command Prompt.
- Read an ADS: `Get-Item -Path file.txt -Stream stream_name` in PowerShell.
- Add/Write to an ADS: `Set-Content -Path file.txt -Stream stream_name -Value "hidden text"` in PowerShell.
- Remove an ADS: `Remove-Item -Path file.txt -Stream stream_name` in PowerShell. _(Note: Be cautious, as some legitimate OS or application functions rely on specific streams)._ [5, 10]

---
# Stream

In this context, a **stream** is an independent sequence of bytes (a set of data) attached to a single file name.

Think of a standard file as a folder with a single piece of paper inside it. NTFS Alternate Data Streams turn that file into a folder that can hold **multiple distinct pieces of paper**, all under the exact same file name.

---

The Two Types of Streams

- **The Main Stream (`$DATA`):**
    - This is the default data sequence.
    - When you open `document.txt`, this is the text you see.
    - Windows counts this stream toward the visible file size.
- **Alternate Data Streams (ADS):**
    - These are extra, hidden data sequences.
    - They are attached using a colon (e.g., `document.txt:hidden_notes.txt`).
    - Windows does not show this data in standard text editors or file properties.

---

A Real-World Analogy: A Shipping Box

Imagine a cardboard box delivered to your house:

- **The Main Stream:** The actual product inside the box.
- **The Alternate Stream:** A packing slip glued flat to the bottom of the box.

Both travel together under one shipping label (the file name). If you just open the top of the box, you only see the product. You have to actively flip the box over and look closely to see the packing slip.

In a computer, that "packing slip" can be text, an image, or even a completely hidden, executable program.