# Alert Triage With Splunk - TryHackMe SOC Level 1

**Module:** SIEM Triage for SOC
**Date completed:** 2026-12-01
**Room link:** https://tryhackme.com/room/alerttriagewithsplunk
**Path:** SOC Level 1

## Overview

This room puts me in the role of an L1 analyst at an MSSP who receives three different alerts and has to triage each one in Splunk. For every scenario I read the alert details first, enriched the host, user, or IP with context, searched the logs, and then decided whether the activity is a true positive that must be escalated. The three scenarios are a brute force attack on a Linux host, scheduled task persistence on a Windows workstation, and a web shell on a vulnerable web server.

## Objectives

- Learn how to properly investigate alerts in a SOC environment
- Understand how to investigate brute force attacks on Linux systems
- Discover persistence mechanisms on Windows systems
- Analyse a web shell on a vulnerable web server
- Investigate alerts for three given scenarios using Splunk

## Prerequisites

- Introduction to SIEM
- Splunk: Basics
- Windows Logging Capabilities
- Log Analysis with SIEM
- Sysmon

## Tools and Concepts

- Splunk searches over one index per scenario, with the All Time range
- Alert triage: start from the alert details (time, host, user, IP) before searching
- Context enrichment: host naming conventions (server or workstation), user role and working hours (identity table), and asset inventory
- SPL commands: `search`, `table`, `sort`, `rex`, `eval`, `stats`, and `values`
- Linux sources: SSH authentication events (`Accepted`, `Failed`, `Invalid user`)
- Windows sources: Security event 4698 (scheduled task created) and process creation logs
- Web access logs: client IP, user agent, URI path, referer, method, and status
- Threat intelligence checks: AbuseIPDB for IP reputation, domain lookups, and web research on a suspicious file name
- True positive classification and escalation to L2 with open questions for incident response

## What I Did

### 1. Linux brute force alert

I began with the alert fields: the source IP was an internal address (so the attacker may already be inside the network), the host name told me little without an asset inventory, and the time was normal working hours. In Splunk I searched SSH events for that IP and filtered for accepted passwords, failed passwords, and invalid users. Invalid usernames are a sign of account enumeration before a brute force. I then used `rex` to extract the action, user name, and source IP and `stats` to count attempts per user. One user stood out with a very high number of failed logins, and a second `stats` including the action showed a successful login for the same account. That confirmed a successful brute force, so the alert is a true positive that goes to L2. In the practice questions I counted the failed attempts, measured how long the attack lasted, and followed the attacker to a privilege escalation and the account they created for persistence.

### 2. Windows scheduled task persistence

For the Windows alert I paused before searching and worked out the context: the host name suggested a workstation, and the user's role (a system engineer) helped judge whether creating tasks was plausible. In Splunk I searched event 4698 with the task name, without filtering by host, to see whether the activity was isolated. The Message field of the event showed the trigger (a daily schedule on a user workstation, which is unusual) and the action: certutil downloading an executable from a suspicious domain into the temp folder under a harmless name, then starting it with PowerShell, all under the user's account. That is persistence, and it was classified as a true positive for L2, with the domain to check on threat intelligence platforms. In the practice questions I traced the process that created the task and its parent, the local group the attacker enumerated during discovery, and the workstation from which the attacker logged in.

### 3. Web shell on a web server

For the web alert I first checked the suspicious IP on AbuseIPDB, where it had been reported as malicious many times. In Splunk I listed all requests from that IP by time and found a large number of login page requests whose user agent was a known brute force tool. Excluding that user agent revealed a POST request to `admin-ajax.php` whose referer was the theme editor pointing at an unexpected `.php` file, which suggests a web shell. Filtering on that file showed successful POST requests to it, and a web search for the file name confirmed that it is a well-known web shell. I classified it as a true positive and escalated it, noting that the logs did not show how the shell was uploaded. In the practice questions I found when the brute force began, the user agent used with the web shell, and how many requests were made through it.

### 4. Open questions for L2

At the end of each scenario I listed what L1 cannot answer and L2 and incident response should: how the attacker got in, how accounts were compromised, how persistence or the web shell was created, and what the attacker did afterwards.

## Result

I completed all the questions in the room, covering the Linux, Windows, and web scenarios.

## Takeaways

- Start with the alert details and context (host type, user role, IP reputation, and time) before searching the SIEM.
- Do not filter too early: leaving out the host showed whether the activity was isolated.
- Counting attempts per user and then checking for a success separates a failed attack from a successful one.
- A scheduled task that downloads a file with a built-in tool and runs it from a temp folder is a classic persistence pattern.
- User agents, referers, and unusual file names in access logs can reveal both the attack tool and a web shell.
- A good L1 verdict includes a classification, the evidence, and the open questions for L2.

I connected this to Log Analysis with SIEM, which gave me the log sources and queries used here, and to the Linux, Windows, and Web Security Monitoring modules, where I analysed the same kinds of activity.

## Skills

- Triaging alerts by reading the alert details and enriching host, user, and IP context
- Writing Splunk searches with `rex`, `eval`, and `stats` to count and group events
- Detecting SSH brute force and confirming a successful compromise
- Analysing Windows scheduled task creation (4698) and the commands inside it
- Spotting web shell activity and brute force tools in web access logs
- Using AbuseIPDB and web research to support a verdict
- Classifying alerts as true positives and escalating with clear next steps
