# Alert Triage With Elastic - TryHackMe SOC Level 1

**Module:** SIEM Triage for SOC
**Type:** Guided challenge room
**Date completed:** 2026-12-01
**Room link:** https://tryhackme.com/room/alerttriagewithelastic
**Path:** SOC Level 1

## Overview

In this guided challenge I act as the on-call SOC analyst for a client whose IIS web server and Windows server triggered several alerts. Using Kibana (the Elastic Stack), I triaged the alerts one by one, correlated events across web logs, Windows Security logs, Sysmon, and PowerShell logs, and reconstructed the attack from the first web request to the actions of the attacker on the server. For each alert I decided whether it was a true positive and what evidence I would give to the senior analyst.

## Objectives

- Use Kibana to analyse common security logs
- Identify key indicators of compromise
- Correlate events across multiple log sources
- Uncover the breach through a series of SOC alerts

## Prerequisites

- Investigating with ELK 101
- Logs Fundamentals
- Windows Logging for SOC
- Sysmon

## Tools and Concepts

- Kibana Discover with a data view, a time range, KQL queries, and fields added as table columns
- Two indices: IIS web logs and Windows host logs
- IIS web log fields: client IP, user agent, request method, URL path, and response status code
- Windows Security events: 4624 (logon), 4732 (member added to a security group), and the User Account Management task (account creation)
- Sysmon Event ID 1 (process creation) with user, parent process, and command line fields
- PowerShell script block logging (event 4104)
- Web exploitation indicators: automated requests to a vulnerable Exchange endpoint (ProxyLogon) and a web shell using a `cmd=` parameter
- Alert triage logic: confirm the alert, scope it, correlate sources, and escalate with evidence

## What I Did

### 1. Setting up Kibana

I selected the correct data view and the entire data range, counted the available logs, and filtered to the IIS web server index. I also reviewed the available fields before building queries, since knowing the fields makes every later query faster.

### 2. Web alerts: exploitation and web shell

The first alert showed POST requests from one IP to a ProxyLogon-related page. I filtered by the client IP and the POST method and built a table of client IP, user agent, method, URL path, and status code. The requests were automated and matched the ProxyLogon vulnerability. A second high-severity alert came minutes later from the same IP, with a `cmd=` parameter in the request, which is a hallmark of web shell activity. I searched GET requests for the suspicious file name and sorted from old to new, and the URL paths showed the commands that were run through the web shell. I classified both alerts as true positives and would escalate them.

### 3. Host alerts: the Administrator logon

The web investigation raised red flags, so I pivoted to the host. An alert reported Administrator access outside business hours. I searched Windows Security event 4624 for the host and user after the alert time, and confirmed when, how (the logon type), and from where (the source IP, the same one as in the web alerts) the logon occurred. I then correlated it with Sysmon process creation events for the same user and time to see the process chain that started with the session.

### 4. Backdoor account and group changes

A critical alert reported a new user account. I searched the Security channel for the User Account Management task after the alert time and read the event IDs and messages to find the account that was created. Another alert flagged suspicious `cmd.exe` use. I listed the child processes of `cmd.exe` for the Administrator, read the commands that created the account and added it to groups (including the Remote Desktop Users group), and then correlated them with Security event 4732 to confirm the group changes.

### 5. PowerShell and activity without an alert

I searched PowerShell script block logs (4104) and read the executed commands in plain text, which began with classic discovery commands such as `whoami`. Not every malicious action raises an alert: the new account also used an archiving tool that the client uses legitimately, so no alert was created. I searched Sysmon for that executable and used timing, parent process, and the account that ran it to judge that it was part of data staging. That completed the timeline: web exploitation, web shell, RDP logon as Administrator, backdoor account via CMD, discovery with PowerShell, and archiving.

## Result

I completed all the questions in the room, covering the Kibana setup, the web alerts, the Windows logon and account creation, the group changes, PowerShell activity, and the archiving tool.

## Takeaways

- Start from the alert details, then widen the search by IP, host, user, and time to see whether the activity is isolated.
- Add the right fields as columns and sort from old to new to read events as a timeline.
- Web logs show how the attacker got in, and host logs show what they did next, so I need both.
- The same IP across web and host alerts links separate alerts into one incident.
- Correlating Sysmon 1 with Security 4732 confirms what the command line did.
- Legitimate tools can be abused without alerts, so context (who ran it, when, and from which parent) decides the verdict.

I connected this to Log Analysis with SIEM and Alert Triage With Splunk, which taught the same triage steps in Splunk, and to the Windows Security Monitoring and Web Security Monitoring modules.

## Skills

- Using Kibana Discover, data views, KQL, and table columns for investigation
- Investigating web exploitation and web shell activity in IIS logs
- Confirming a logon with event 4624 and tracing it with Sysmon process creation
- Detecting backdoor account creation and group changes (Security events and 4732)
- Reading PowerShell script block logs and linking commands to attacker discovery
- Finding malicious use of legitimate tools that did not raise an alert
- Building an attack timeline across web, Security, Sysmon, and PowerShell logs
