# Benign (Challenge) - TryHackMe SOC Level 1

> **This is a challenge room, not a guided lesson.** There is no new theory. It tests how I investigate a compromised host in Splunk on my own.

**Module:** SIEM Triage for SOC
**Type:** Challenge (medium, premium room, about 150 minutes)
**Date completed:** 2026-12-01
**Room link:** https://tryhackme.com/room/benign
**Path:** SOC Level 1

## Overview

A client's IDS flagged suspicious process execution that suggested a host from the HR department was compromised. Tools for network information gathering and scheduled tasks were run on it, which confirmed the suspicion. Because of limited resources, only process creation logs (Windows Event ID 4688) were pulled and ingested into one Splunk index. My task was to investigate those logs and reconstruct what the attacker did: find an imposter account, the infected user, the scheduled tasks, the living-off-the-land binary used for the download, and the site, file, and URL involved in the payload delivery.

## Objectives

- Investigate host-centric process execution logs in Splunk
- Use the network segmentation (IT, HR, and Marketing departments) as context for the investigation
- Spot an account that does not belong in the environment
- Identify suspicious use of a built-in Windows binary to download a payload
- Extract the IOCs of the attack: user, binary, date, third-party host, saved file, and full URL

## Tools and Concepts

- Splunk searches over one index of Windows Security event 4688 (process creation)
- Fields such as user, host, process name, and command line, plus the time range selection
- Department context (a user list per department) to detect activity outside someone's normal role
- Living-off-the-land binaries (LOLBins) used for downloads, and scheduled tasks created with `schtasks`
- SPL commands: `search`, `stats count by`, `table`, `sort`, `dedup`, `rex`, and `timechart`
- Third-party file sharing hosts used for payload delivery, and IOC extraction (host, URL, and file name)

## What I Did

### 1. Scoping the data

I selected the time range for the month in the question and counted the events, to know the size of the data set before any filtering. Using a defined time range keeps results comparable and queries fast.

### 2. Finding the imposter

Before searching for malicious commands, I listed all users that appear in the logs and compared them with the known users per department. Anyone not on the list, or a name that looks like a lookalike of a real one, is a strong red flag. This is a quick way to find a rogue account with `stats count by` on the user field.

### 3. Narrowing to the HR department

Using the department list, I filtered the logs to the HR users and looked at the processes each of them ran. Network discovery tools and `schtasks` activity stood out, which identified the user who was running scheduled tasks. Another HR user ran a trusted Windows binary with a download command line, which matched the IDS suspicion.

### 4. The LOLBIN download

I searched the command lines of that user for download arguments and found the built-in binary that was used to fetch the payload. From the same event I took the date it ran and the third-party file sharing host the infected machine contacted, and from the full command line I extracted the complete URL (scheme, host, and path).

### 5. Post-exploitation file

After the download, a file was saved on the host from the C2 server. I followed the command lines after the download event to find its name, and then used the pattern given in the room to identify the secret content that tied the file to the alert.

## Result

I completed all the questions in the challenge: the event count, the imposter, the scheduled task user, the download user and binary, the date, the file sharing host, the saved file, the secret code, and the full URL.

## Takeaways

- Start with a time range and a count, then list the users before looking for commands.
- Department context turns a log list into evidence, because a tool is only suspicious when it does not fit the user's role.
- Process creation logs with full command lines are enough to see discovery, scheduled tasks, and LOLBin downloads.
- Look for built-in binaries with URLs in their command line, because attackers use trusted tools to avoid dropping malware first.
- Every download event gives several IOCs at once: the user, the binary, the date, the host, the URL, and the file name.
- A lookalike username can be an imposter, so compare names carefully.

I connected this to Living Off the Land Attacks (the abused binaries), Alert Triage With Splunk (the same SPL triage steps), and ItsyBitsy (a similar investigation from network logs).

## Skills

- Investigating compromised hosts from Windows process creation logs (4688) in Splunk
- Using organisational context to judge whether activity fits a user
- Detecting imposter accounts and lookalike usernames
- Finding scheduled task activity and network discovery commands
- Spotting LOLBin downloads in command lines and extracting the URL, host, and file name
- Building an attack timeline from a single log source
