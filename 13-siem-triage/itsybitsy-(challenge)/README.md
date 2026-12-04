# ItsyBitsy (Challenge) - TryHackMe SOC Level 1

> **This is a challenge room, not a guided lesson.** There is no new theory. It tests how I investigate network connection logs in Kibana on my own.

**Module:** SIEM Triage for SOC
**Type:** Challenge
**Date completed:** 2026-12-01
**Room link:** https://tryhackme.com/room/itsybitsy
**Path:** SOC Level 1

## Overview

During normal SOC monitoring, an analyst sees an IDS alert about possible command and control (C2) communication from a user in the HR department. The alert says that a suspicious file with a malicious pattern was accessed. A week of HTTP connection logs was pulled and ingested into one index in Kibana. Only the connection logs are available, so I have to reconstruct what happened from network data alone: find the infected host, how it downloaded a file, which site and C2 it contacted, and what file was accessed.

## Objectives

- Investigate an IDS alert about possible C2 communication using only HTTP connection logs
- Identify the suspected user's machine from the logs
- Find the legitimate Windows binary that was used to download from the C2 server
- Identify the file sharing site, the full C2 URL, and the accessed file
- Retrieve the secret content of the file

## Tools and Concepts

- Kibana Discover with the connection logs index and a custom time range
- Filtering by time range, user, source IP, user agent, host, and URL
- HTTP connection log fields: source IP, destination host, URI, method, user agent, and status
- Living-off-the-land binaries (a trusted Windows tool used to download files)
- File sharing sites abused as C2 infrastructure, and defanging URLs in notes
- Basic IOC extraction: IP, tool, domain, URL, and file name

## What I Did

### 1. Scoping the data

I set the time range for the month in the question and counted the events, to understand the size of the data I was working with. Starting with a time filter keeps queries fast and makes later counts comparable.

### 2. Finding the infected machine

From the alert I knew the user, so I searched the logs to find the IP address that belongs to that user's machine. Once I had the IP, I used it as the main filter for everything else.

### 3. Finding the download tool

I filtered the logs to the infected IP and looked at the user agent and the requests it made. The download came from a legitimate Windows binary, which I identified from the user agent, a classic living-off-the-land technique that avoids dropping new malware first.

### 4. Following the C2 and the file sharing site

I then looked at which external hosts the machine contacted during the period. One was a well-known file sharing site that malware authors also use as a C2 channel. From the requests to it I extracted the full URL of the C2 the host connected to (defanged in my notes) and the name of the file that was accessed.

### 5. Retrieving the content

The last step was to open the file on the file sharing site and read the secret code inside it. This was the evidence tying the user's activity to the IDS alert.

## Result

I completed all the questions in the challenge: the event count, the infected IP, the download binary, the file sharing site, the C2 URL, the accessed file, and the secret code.

## Takeaways

- A time filter and a source IP filter are the fastest way to narrow a week of logs to one host.
- The user agent can reveal a legitimate tool used for malicious downloads.
- Trusted sites (file sharing and paste sites) can serve as C2 channels, so reputation alone does not clear a domain.
- Connection logs alone can already produce a full IOC set: the IP, the tool, the domain, the URL, and the file.
- Defang URLs and IPs when writing them in tickets and notes.

I connected this to Alert Triage With Elastic (Kibana filtering and correlation), to Living Off the Land Attacks (abuse of trusted Windows binaries), and to IP and Domain Threat Intel (enriching C2 infrastructure).

## Skills

- Investigating an IDS alert from network connection logs in Kibana
- Identifying an infected host from a user and IP
- Spotting living-off-the-land downloads through user agents
- Recognising file sharing sites used as C2 infrastructure
- Extracting IOCs (IP, tool, domain, URL, and file) from connection logs
- Writing safe, defanged indicators in investigation notes
