# Day 18 – Homemade

## Overview

This challenge focused on Living Off the Land (LOTL) techniques and how attackers abuse legitimate Windows utilities to execute malicious code, download files, and establish persistence.

The investigation involved analyzing Sysmon event logs to reconstruct an attack chain that began with a phishing website and progressed through encoded PowerShell execution, malicious file downloads, and scheduled task persistence.

## Objectives

- Understand Living Off the Land techniques and the abuse of legitimate Windows binaries (LOLBins).
- Recognize why traditional antivirus solutions may miss malicious activity involving trusted system utilities.
- Analyze Sysmon logs to reconstruct process execution and network activity.
- Decode encoded PowerShell commands.
- Identify malicious downloads and persistence mechanisms.

## Investigation Environment

The lab provided three Sysmon event log files on the Windows desktop:

- `task3-logs.evtx`
- `task4-logs.evtx`
- `task5-logs.evtx`

I opened each file in Windows Event Viewer and examined the relevant event details to reconstruct the attack sequence.

## Investigation

### 1. Living Off the Land (LOTL)

Living Off the Land involves using legitimate, trusted operating system tools to perform malicious actions rather than introducing custom malware.

These tools may already be installed, digitally signed, and commonly used by system administrators. Their presence alone does not indicate malicious activity.

The investigation demonstrated why defenders must examine how a tool is being used, its parent process, command-line arguments, network connections, and resulting activity.

The LOLBAS project provides a reference for Windows binaries and their documented abuse techniques.

### 2. Initial Execution and PowerShell Analysis

I examined the provided `task3-logs.evtx` file using Windows Event Viewer.

The Sysmon logs provided evidence of process creation and network activity associated with the initial execution.

The PowerShell command was Base64 encoded, so I used CyberChef to decode it.

**CyberChef workflow:**
1. Copied the encoded command from the Sysmon event details.
2. Added the From Base64 operation.
3. Added Decode Text using UTF-16LE (1200).
4. Examined the decoded PowerShell command.

The decoded command revealed that PowerShell was using a download-and-execute technique to retrieve a script from an external server and execute it directly in memory.

This demonstrated how encoded commands can conceal malicious activity from casual inspection and why analysts need to decode and examine suspicious command-line arguments.

### 3. Malicious File Download

I opened `task4-logs.evtx` in Windows Event Viewer and examined the Sysmon event details.

The investigation included:
- Process creation events (Event ID 1).
- Network connection events (Event ID 3).
- File creation events (Event ID 11).

By examining the process details and command-line arguments, I identified the abuse of `certutil.exe`, a legitimate Windows certificate utility, to download a file.

The network and file creation events provided supporting evidence that the download had occurred.

This demonstrated why identifying a suspicious process requires more than looking at its executable name. Its arguments, parent process, network activity, and resulting file activity provide important context.

### 4. Persistence Through Scheduled Tasks

I opened `task5-logs.evtx` in Windows Event Viewer and examined the Sysmon process creation events (Event ID 1).

The logs showed that the attacker used `schtasks.exe`, a legitimate Windows command-line utility for creating and managing scheduled tasks, to establish persistence.

Scheduled tasks are commonly used by Windows and administrators to automate legitimate activities. However, attackers can abuse them to ensure malicious programs execute automatically when a user logs in or another configured trigger occurs.

This investigation demonstrated how a trusted Windows utility can be misused to maintain access to a compromised system.

## Skills Demonstrated

- Windows Event Viewer and EVTX log analysis
- Sysmon event analysis
- Process creation and parent-child relationship investigation
- PowerShell command decoding
- Base64 and UTF-16LE encoding analysis
- CyberChef usage
- Living Off the Land and LOLBin identification
- Network activity investigation
- File creation event analysis
- Windows scheduled task persistence
- Attack-chain reconstruction through event correlation

## Tools and Technologies

- Windows Event Viewer
- Sysmon
- CyberChef
- PowerShell
- `certutil.exe`
- Windows Scheduled Tasks
- LOLBAS project

## Lessons Learned

- Legitimate Windows utilities can be abused to perform malicious activities.
- Traditional antivirus detection may miss attacks that rely on trusted system tools rather than custom malware.
- Encoded PowerShell commands should be decoded and investigated rather than treated as unreadable data.
- Sysmon provides valuable visibility into process creation, network connections, and file creation.
- Correlating multiple event types helps reconstruct an attack more effectively than examining individual events in isolation.
- Scheduled tasks are a legitimate administrative feature but can also provide attackers with persistence.
- Detection should focus on behavior, context, and relationships between processes rather than relying solely on executable names.

## Portfolio Notes

This writeup documents the investigative process and defensive concepts without publishing challenge-specific answers, malicious indicators, exact command-line answers, or recovered artifacts.
