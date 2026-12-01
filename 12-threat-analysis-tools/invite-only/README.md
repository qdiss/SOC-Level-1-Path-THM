# Invite Only - TryHackMe SOC Level 1

**Module:** Threat Analysis Tools
**Type:** Challenge (easy, premium room, about 60 minutes)
**Date completed:** 2026-12-01
**Room link:** https://tryhackme.com/room/invite-only
**Path:** SOC Level 1

## Overview

In this challenge I work as an SOC analyst for a managed server provider, supporting an L3 analyst during incident response. An L1 analyst escalated two findings: a flagged IP address and a flagged SHA256 hash. My task is to analyse them further and distil what I find into usable threat intelligence, using a threat intelligence search application (TryDetectThis2.0) inside the lab VM.

## Objectives

- Enrich a flagged file hash and a flagged IP address
- Pivot from one indicator to related files, execution parents, and dropped files
- Link the indicators to a malware family
- Find the original report that mentions the indicators and extract the attacker's tools and techniques

## Tools and Concepts

- TryDetectThis2.0, a threat intelligence search application that holds the data for the lab
- Hash enrichment: file name, file type, execution parents, and dropped files
- IP enrichment: files related to an IP address and the malware family that connects them
- Pivoting between indicators and recording hashes for later use
- Public research reports found through a web search
- Attacker tradecraft from a report: credential and cookie theft, phishing technique, and redirection platforms

## What I Did

### 1. Profiling the flagged hash

I searched the flagged SHA256 hash in TryDetectThis2.0 and recorded its basic properties: the file name and file type. I wrote down the hash value of every file I found, because the later questions depend on them.

### 2. Pivoting through execution parents and dropped files

I looked at the execution parents of the flagged file and listed them in chronological order to understand which files launched it. I then identified the file that it drops and noted its hash. Searching the hash of one of the parents showed several malicious files dropped during execution, which I listed in the order they appear in the tool.

### 3. Pivoting from the flagged IP

I analysed the files related to the flagged IP address to see what ties them together. Their detections and labels pointed to one malware family, which connects the IP and the hash into a single campaign.

### 4. Finding the original report

I used a web search with the indicators and the malware family name to find the original report where these indicators are mentioned. From the report I extracted the attacker's tradecraft: the tool used to steal browser cookies, the phishing technique, and the platform used to redirect users to malicious servers. This turns the individual indicators into context that an L3 analyst or incident response team can use.

## Result

I completed all 10 questions in the challenge, covering the hash and IP analysis, the pivots, and the report findings.

## Takeaways

- Record every hash and indicator during an investigation, because later pivots depend on them.
- Execution parents and dropped files show the infection chain around a single file.
- Related files of an IP can connect it to a malware family and a campaign.
- A public report gives context that raw indicators lack: the attacker's tools, techniques, and infrastructure.
- Combining several indicators (file, IP, and report) gives a stronger conclusion than any single lookup.

I connected this to File and Hash Threat Intel and IP and Domain Threat Intel, where I practised the same enrichment steps, and to Intro to Cyber Threat Intel, where the output of this kind of analysis is turned into intelligence for other teams.

## Skills

- Enriching a file hash and an IP address with a threat intelligence tool
- Tracing execution parents and dropped files to understand an infection chain
- Linking indicators to a malware family
- Finding and reading a threat report to extract attacker tools and techniques
- Turning raw indicators into usable intelligence for L3 and incident response
