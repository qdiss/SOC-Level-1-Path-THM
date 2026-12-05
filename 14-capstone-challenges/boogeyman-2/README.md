# Boogeyman 2 (Challenge) - TryHackMe SOC Level 1

> **This is a capstone challenge room, not a guided lesson.** There is no new theory. It combines the skills of the whole SOC Level 1 path in one investigation.

**Module:** SOC Level 1 Capstone Challenges
**Type:** Challenge (medium, premium room, about 60 minutes)
**Date completed:** 2026-12-04
**Room link:** https://tryhackme.com/room/boogeyman2
**Path:** SOC Level 1

## Overview

The Boogeyman threat group returns with improved tactics after the first attack. A human resources specialist receives a job application whose attached resume is malicious, and her workstation is compromised. The security team flagged suspicious commands on the machine. I get two artefacts: a copy of the phishing email and a memory dump of the victim's workstation. My task is to analyse the compromise and assess its impact, using email analysis, macro analysis, and memory forensics.

## Objectives

- Analyse a phishing email and the malicious document attached to it
- Extract and read the macro in the document to find the stage 2 download
- Use memory forensics to trace the processes, files, and connections created by the payload
- Identify the persistence mechanism that the attacker set up

## Prerequisites

- Phishing Analysis Fundamentals
- Phishing Analysis Tools
- Boogeyman 1
- Volatility

## Tools and Concepts

- Email header analysis to find the sender and victim addresses
- Hashing the attachment (MD5) to get an identifier for threat intelligence lookups
- `olevba` (from the Oletools suite) to extract and read VBA macros from an Office document
- Volatility 3 (`vol -f memorydump.raw <plugin>`) to list processes, command lines, network connections, and files in a memory dump
- Process analysis with PID and parent PID to link the document, the stage 2 payload, the C2 process, and persistence
- Indicators: URLs, file paths, IP address and port, and the scheduled task command
- Attack chain concepts: initial access, execution, command and control, and persistence

## What I Did

### 1. Email and attachment analysis

I examined the phishing email to identify the sending address, the victim's address, and the name of the attached document. I calculated the hash of the attachment so it can be searched in threat intelligence tools and shared as an IOC.

### 2. Macro analysis

I ran `olevba` on the document to extract its VBA macro. The macro contained the URL from which the stage 2 payload is downloaded, which turns the document into a source of network indicators.

### 3. Memory forensics with Volatility

The memory dump showed what happened after the document was opened. With Volatility plugins I traced:

- The process that executed the downloaded stage 2 payload, its full file path, its PID, and its parent PID
- The URL of a malicious binary that the stage 2 payload downloaded
- The malicious process that established the command and control connection, with its PID and path
- The remote IP address and port of that connection
- The location of the malicious attachment inside the victim's file system, as seen in memory

Comparing PIDs and parent PIDs let me connect the document, the stage 2 payload, and the C2 process into one process chain.

### 4. Persistence

Right after the C2 callback, the attacker created a scheduled task to keep access to the machine. I found the full command used to create it in the memory dump, which completes the timeline from the phishing email to persistence.

## Result

I completed all the questions in the challenge, covering the email, macro, memory forensics, and persistence findings.

## Takeaways

- Email and document analysis give the first indicators: sender, victim, file hash, and the download URL inside the macro.
- Memory dumps show processes, paths, and network connections that may never appear in disk logs.
- PID and parent PID relationships turn a list of processes into an attack chain.
- Persistence often follows the first C2 callback, so I check scheduled tasks and similar mechanisms soon after.
- Collecting URLs, paths, hashes, and IP:port pairs gives a full IOC set for detection and blocking.

I connected this to Boogeyman 1 (the same group and a similar phishing start), the Phishing Analysis module, and the Malware Concepts module (macro and payload analysis).

## Skills

- Analysing phishing emails and hashing attachments
- Extracting macros from Office documents with `olevba`
- Running Volatility plugins on a memory dump to find processes, paths, and connections
- Linking processes through PID and parent PID
- Finding persistence mechanisms (scheduled tasks) in memory
- Collecting IOCs for an incident report
