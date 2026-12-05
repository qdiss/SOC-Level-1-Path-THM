# Tempest (Challenge) - TryHackMe SOC Level 1

> **This is a capstone challenge room, not a guided lesson.** There is no new theory. It combines the skills of the whole SOC Level 1 path in one investigation.

**Module:** SOC Level 1 Capstone Challenges
**Type:** Challenge (medium, premium room, about 120 minutes)
**Date completed:** 2026-12-04
**Room link:** https://tryhackme.com/room/tempest
**Path:** SOC Level 1

## Overview

In this room I act as an incident responder for a workstation affected by a full attack chain. The SOC analyst already confirmed a critical alert: a malicious document with a `.doc` extension was downloaded with Chrome and executed a chain of commands. I get three artefacts from the compromised machine (Sysmon logs, Windows Event Logs, and a packet capture) and must reconstruct the incident from the document to the final persistence, using event correlation across endpoint and network data.

## Objectives

- Analyse endpoint and network logs from a compromised asset
- Correlate events across Sysmon, Windows Event Logs, and a packet capture
- Reconstruct a full attack chain: initial access, execution, command and control, internal reconnaissance, privilege escalation, and persistence
- Verify artefact integrity with file hashes before the investigation

## Prerequisites

- Windows Event Logs
- Sysmon
- Wireshark: Packet Operations
- Brim

## Tools and Concepts

- File hashing with PowerShell (`Get-FileHash -Algorithm SHA256`) to verify the artefacts before analysis
- EvtxECmd to parse `.evtx` logs into CSV, and Timeline Explorer to filter and navigate them
- SysmonView to visualise related Sysmon events for a process (needs the log exported as XML from Event Viewer)
- Event Viewer, Wireshark, and Brim (with Zeek-style filters such as `_path=="http"`) for network analysis
- Sysmon events: process creation (1), network connection (3), file creation (11), DNS query (22), and process and parent process IDs for correlation
- Windows events for account creation and additions to sensitive groups
- Event correlation: matching source and destination IP, port, protocol, process name, user, and machine name across log sources
- Attack concepts: malicious document exploit, encoded PowerShell, stage 2 payloads, HTTP C2, reverse SOCKS proxy, privilege abuse, and persistence

## What I Did

### 1. Preparing the artefacts

Before the investigation I calculated the SHA256 hash of each artefact (the packet capture, the Sysmon log, and the Windows Event Log) to confirm they match what was expected. I then converted the `.evtx` files to CSV with EvtxECmd and loaded them in Timeline Explorer, and exported the Sysmon log to XML for SysmonView.

### 2. The malicious document

Following the child processes of `WinWord.exe` in Sysmon, I found the document, the compromised user and machine, and the PID of the Word process. DNS query events (22) showed the malicious domain and the IP it resolved to. The document ran an encoded command, and decoding the base64 string revealed the command chain and the exploit used for remote code execution (identified by its CVE number).

### 3. Stage 2

I followed the children of `explorer.exe` and the process and file creation events after the document executed. This showed where the payload was written, the command that runs it at login, the hash of the stage 2 binary, and the C2 domain and port it connects to.

### 4. Network traffic

With Brim and Wireshark I searched the packet capture for the domains and IPs I had collected. I found the URL of the payload embedded in the document, the encoding used on the C2 connection, the parameter that carries command output, the URL where the binary asks for commands, the HTTP method, and the programming language indicated by the user agent.

### 5. Internal reconnaissance

Decoding the encoded C2 traffic showed the commands and output of the attacker. The attacker found a sensitive file on the machine, enumerated the listening ports, and set up a reverse SOCKS proxy. I identified the command used to start it, the hash and the real name of the tool, and the service the attacker then used to authenticate with the harvested credentials.

### 6. Privilege escalation and persistence

After checking the user's privileges, the attacker downloaded a binary to abuse one of them. I identified the binary and its hash, the tool it belongs to, the abused privilege, a second binary that created a new C2 connection on another port, and the port used. With SYSTEM access, the attacker created two user accounts. I found the failed attempt that was missing an option, the Windows event IDs for account creation and group membership change, the command that added an account to the local administrators, and the final command used to maintain persistent administrative access.

## Result

I completed all the questions in the challenge, covering the document, stage 2, network traffic, reconnaissance, privilege escalation, and persistence.

## Takeaways

- Verify the hash of every artefact before analysis, so the evidence is the evidence I expect.
- Start from the parent process of the alert and follow its children, correlating by PID and parent PID.
- Combine Sysmon (which process did it) with packet captures (what was sent) to understand a connection fully.
- Decoding C2 traffic shows the attacker's commands, and what they discover often explains the next step.
- Attackers chain low-privilege access, a proxy, a privilege abuse tool, and new accounts, so persistence appears late in the timeline.
- Windows event IDs for account creation and group changes confirm what the command line attempted.

I connected this to Windows Threat Detection (Sysmon and event logs), Network Traffic Analysis (Wireshark), and Intro to Malware Analysis (hashing and decoding payloads).

## Skills

- Verifying artefacts with file hashes
- Parsing and filtering event logs with EvtxECmd and Timeline Explorer
- Visualising process relationships with SysmonView
- Following process trees and correlating Sysmon with Windows Event Logs
- Investigating HTTP C2 traffic in Brim and Wireshark and decoding its contents
- Detecting reverse proxies, privilege abuse, new accounts, and persistence
- Building a complete attack timeline from several log sources
