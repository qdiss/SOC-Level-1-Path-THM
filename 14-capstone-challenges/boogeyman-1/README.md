# Boogeyman 1 (Challenge) - TryHackMe SOC Level 1

> **This is a capstone challenge room, not a guided lesson.** There is no new theory. It combines the skills of the whole SOC Level 1 path in one investigation.

**Module:** SOC Level 1 Capstone Challenges
**Type:** Challenge (medium, premium room, about 120 minutes)
**Date completed:** 2026-12-04
**Room link:** https://tryhackme.com/room/boogeyman1
**Path:** SOC Level 1

## Overview

A new threat group called Boogeyman, known for targeting the logistics sector, sends a follow-up email about an unpaid invoice to an employee of a finance department. The attached document is malicious and compromises her workstation. Phishing reports from other finance employees suggest a targeted attack. I am given three artefacts: the phishing email, PowerShell logs from the workstation in JSON format, and a packet capture from the same machine. My task is to analyse the attack from the initial email to its objective and assess the impact.

## Objectives

- Analyse a phishing email and rebuild its attachment
- Extract the payload from a malicious shortcut file
- Reconstruct the attacker's actions from PowerShell logs
- Confirm and extend the findings with the packet capture
- Assess what was accessed and exfiltrated

## Prerequisites

- Phishing Analysis Fundamentals
- Phishing Analysis Tools
- Windows Event Logs
- Wireshark: Traffic Analysis
- Tshark: The Basics

## Tools and Concepts

- Thunderbird, or manual decoding with `cat`, `grep`, `sed`, and `base64`, to analyse the email and rebuild the attachment
- Email header analysis (sender, victim, DKIM-Signature, and List-Unsubscribe headers) to find a third-party mail relay service
- LNKParse3 to read a shortcut file and its command line arguments
- Base64 decoding of an encoded PowerShell command
- `jq` to parse and sort JSON PowerShell logs by timestamp and print selected fields
- Wireshark and Tshark to follow streams and find the attacker's commands and outputs
- Attack chain concepts: initial access, execution, discovery, credential access, exfiltration, and command and control

## What I Did

### 1. Analysing the phishing email

I opened the email and read its headers to find who sent it and who received it. The DKIM-Signature and List-Unsubscribe headers revealed the third-party mail relay service that the attacker used to send the message. I rebuilt the attachment, an encrypted archive, by decoding the content at the bottom of the file or by saving it from the email client, and I extracted the file inside it.

### 2. Reading the malicious shortcut

The payload inside the archive was a shortcut file. With LNKParse3 I read its fields and found an encoded PowerShell command in the command line arguments. Decoding it showed the starting point of the endpoint activity.

### 3. PowerShell log analysis

I used the decoded command to find its first execution in the PowerShell logs. Since the data is JSON, I parsed it with `jq`, sorted the logs by time, and printed only the fields I needed, ignoring redundant events. From the commands I found:

- The domains the attacker used to host files and for command and control
- An enumeration tool downloaded by the attacker, and the files it was used to read
- The sensitive files that were exfiltrated, the encoding used, and the tool used for the transfer

### 4. Network analysis

I used the domains and ports from the PowerShell logs to filter the packet capture. All commands and outputs of the attacker were stored in it, so I followed the streams of the notable commands. I identified the software used for the file and payload server, the HTTP method used by the C2 for command output, and the protocol used for exfiltration. Using what I learned about the encoding, I decoded the exfiltrated data and recovered what the files contained, which showed the full impact.

## Result

I completed all the questions in the challenge, covering the email analysis, shortcut analysis, PowerShell logs, and the packet capture.

## Takeaways

- Email headers show infrastructure details such as the relay service used to send a phishing message.
- A malicious shortcut file can hide an encoded PowerShell command, and decoding it gives the first step of the endpoint timeline.
- `jq` makes large JSON logs searchable, and sorting by timestamp turns them into a timeline.
- Network captures can hold the attacker's commands and their output, so they confirm what the endpoint logs showed.
- Reading the encoding of exfiltrated data lets me recover what was stolen and describe the real impact.

I connected this to the Phishing Analysis module (email and attachment analysis), Windows Security Monitoring (PowerShell activity), and Network Traffic Analysis (Wireshark streams).

## Skills

- Analysing phishing emails and rebuilding attachments
- Extracting payloads from shortcut files and decoding PowerShell commands
- Parsing and sorting JSON logs with `jq`
- Reconstructing attacker activity from PowerShell logs
- Following streams and decoding exfiltrated data in a packet capture
- Assessing the impact of a compromise and listing the attacker's infrastructure
