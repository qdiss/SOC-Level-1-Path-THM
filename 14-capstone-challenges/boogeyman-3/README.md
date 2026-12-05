# Boogeyman 3 (Challenge) - TryHackMe SOC Level 1

> **This is a capstone challenge room, not a guided lesson.** There is no new theory. It combines the skills of the whole SOC Level 1 path in one investigation.

**Module:** SOC Level 1 Capstone Challenges
**Type:** Challenge (medium, premium room, about 60 minutes)
**Date completed:** 2026-12-04
**Room link:** https://tryhackme.com/room/boogeyman3
**Path:** SOC Level 1

## Overview

After the earlier attacks, a logistics company hires a managed security service provider for its SOC, but the Boogeyman group is still present. Using email access from an earlier compromise, the attackers target the company's CEO with a phishing email that carries a disk image attachment. The CEO opens it, sees nothing happen, and reports it. I investigate the CEO's workstation in an Elastic Stack instance and reconstruct a full attack chain from the stage 1 payload to ransomware preparation, covering the period of two days in August 2023.

## Objectives

- Analyse the new tactics, techniques, and procedures (TTPs) of the Boogeyman group
- Trace the stage 1 payload, persistence, and command and control
- Follow privilege escalation, credential dumping, and lateral movement across machines
- Identify the attack on the domain controller and the ransomware download

## Prerequisites

- Elastic Stack: The Basics (Investigating with ELK 101)
- Boogeyman 1
- Boogeyman 2

## Tools and Concepts

- Kibana Discover with KQL queries, a fixed time range, and fields added as columns
- Process creation events with PID, parent process, and full command lines
- Scheduled task creation, UAC bypass techniques, credential dumping tools, and pass-the-hash style lateral movement
- Network share enumeration, file access over remote shares, and remote execution
- DCSync attacks against a domain controller (dumping password hashes through replication)
- Attack chain concepts: initial access, execution, persistence, privilege escalation, credential access, lateral movement, and impact
- Indicators: command lines, IP and port pairs, usernames, hashes, hostnames, and download links

## What I Did

### 1. Stage 1 payload and persistence

From the disk image on the CEO's workstation, I found the process that executed the stage 1 payload and its PID. I followed the payload as it implanted a file into another location and later executed it, and as it created a scheduled task for persistence. For each step I read the full command line.

### 2. Command and control and privilege escalation

The implanted file started a C2 connection, and I identified the remote IP and port. The attacker then discovered that the account was a local administrator and used a process to bypass UAC and gain high privileges.

### 3. Credential dumping and first lateral movement

With high privileges, the attacker downloaded a credential dumping tool from a public code hosting site and dumped the credentials on the machine. I found the source of the tool, the new username and hash pair, and how the attacker used it to access another machine. Using these credentials, the attacker enumerated file shares and read a file from a remote share, which contained a new set of credentials.

### 4. Lateral movement to the second machine

I traced the attacker's lateral movement attempt to the second machine, including the attacker's own lab hostname and the parent process of the malicious command on the second machine. There the attacker dumped hashes again and obtained another credential pair.

### 5. Domain controller and ransomware

The attacker gained access to the domain controller and performed a DCSync attack to dump password hashes, including more accounts than the administrator. Finally, the attacker downloaded a ransomware binary from a remote link, which showed that the incident was heading toward an encryption event.

## Result

I completed all the questions in the challenge, covering the stage 1 payload, persistence, C2, privilege escalation, credential dumping, both lateral movements, DCSync, and the ransomware download.

## Takeaways

- A phishing attachment that appears to do nothing can still start a full intrusion, so users should always report it.
- Following PIDs and full command lines in Kibana reveals each stage of an attack.
- Credentials found by one stage (dumped hashes or a file on a share) drive the next stage of lateral movement.
- Attackers escalate step by step, from a user to a local administrator to the domain controller, so early detection limits the damage.
- DCSync shows how a domain compromise exposes every account in the environment.
- A good timeline connects separate machines and accounts into one story and shows where defenders could have intervened.

I connected this to Boogeyman 1 and 2 (earlier stages of the same group), to Alert Triage With Elastic (the same Kibana workflow), and to the Windows Security Monitoring and Cyber Defence Frameworks modules (the kill chain and MITRE ATT&CK).

## Skills

- Investigating a multi-stage intrusion in Kibana with KQL
- Tracing stage 1 payloads, implanted files, and scheduled task persistence
- Recognising UAC bypass, credential dumping, and lateral movement in process logs
- Following credentials across machines and remote shares
- Identifying DCSync activity on a domain controller
- Building a full attack timeline from workstation to domain controller
