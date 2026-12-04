# Log Analysis with SIEM - TryHackMe SOC Level 1

**Module:** SIEM Triage for SOC
**Date completed:** 2026-12-01
**Room link:** https://tryhackme.com/room/loganalysiswithsiem
**Path:** SOC Level 1

## Overview

This room shows how a SOC analyst uses a SIEM (Splunk) to analyse and correlate logs and find malicious activity and compromised assets. It explains the main benefits of a SIEM (centralisation, correlation, and historical events), the log sources that feed it (host-based, network-based, and web-based), and two common pitfalls: time zones and log normalisation. Then I practised in Splunk on Windows, Linux, and web logs, each with a hands-on investigation.

## Objectives

- Discover the data sources that are ingested into a SIEM
- Understand the importance of data correlation
- Learn the value of Windows, Linux, web, and network logs during an investigation
- Practise analysing malicious behaviour

## Prerequisites

- Introduction to SIEM
- Windows Logging Capabilities
- Cyber Kill Chain
- Sysmon

## Tools and Concepts

- Splunk Web, searching with the All Time range and one index per practical task
- SIEM benefits: centralisation, correlation, and historical events
- Log source types: host-based (workstations and servers), network-based (firewalls, routers, IDS and IPS), and web-based (web servers and applications)
- Time pitfalls (UTC versus local time and SIEM time zone settings) and log normalisation (different formats converted into one structure)
- Windows data sources: Sysmon (Event ID 1 process creation, Event ID 3 network connection) and Windows Event Logs (Security 4720 and 4722 for account creation and enabling, System 7045 and 7036 for service creation and start and stop)
- Linux data sources: `auth.log` (SSH logins and sudo or su usage) and `syslog` (cron jobs and services)
- Web access logs: login page requests, POST and GET patterns, status codes, user agents, and request counts
- SPL commands: `table`, `search`, `sort`, `stats`, `bin`, `where`, `rex`, and `timechart`

## What I Did

### 1. Why a SIEM helps

- **Centralisation:** one place to search endpoint, IDS, and other logs instead of logging into each system separately
- **Correlation:** linking separate events into one story, for example enriching an IDS scan alert with Windows or Sysmon logs to see who ran it and with which tool
- **Historical events:** checking past activity, for example whether a user has logged in from a given location before

### 2. Log sources, time, and normalisation

I reviewed host-based, network-based, and web-based sources and why each matters in an investigation. Logs can come from different time zones, so a gap between my local time and the SIEM time does not mean logs arrived late. Normalisation converts JSON, XML, and plain text logs into one consistent structure, which makes searching and linking events much easier.

### 3. Windows logs in Splunk

I followed a compromised host through three log sources:

- **Sysmon process creation (Event ID 1):** an encoded PowerShell command launched by a script from a public folder
- **Sysmon network connection (Event ID 3):** a suspicious process from a temp folder connecting to an unusual port on an external IP, which I would also check on threat intelligence platforms
- **Security logs (4720 and 4722):** a new backup user account created and enabled, which suggests persistence
- **System logs (7045 and 7036):** a new service launching a malicious file from the temp folder as SYSTEM, which suggests privilege escalation

In the practice scenario I started from an alert about a suspicious connection on one port of a Windows host. I identified the destination IP, the process that opened the connection, its MD5 hash, and the scheduled task created on the system.

### 4. Linux logs in Splunk

- **`auth.log`:** searching successful and failed SSH logins for one user showed a likely successful brute force, which should be escalated to L2. Searching for `su` and sorting by time showed the move to root.
- **`syslog`:** searching cron entries for scripting languages and shells showed a script run every five minutes and a reverse shell attempt, which are persistence mechanisms.

In the practice scenario I investigated the creation of a new SSH user on an Ubuntu server. I worked out when the account was created, which user escalated to root first, the IP that user logged in from, the number of failed logins before that success, and the port the persistence mechanism connects to. Failed-login counts need care because syslog can compress repeated messages into one line.

### 5. Web logs in Splunk

I used access log queries for three attack types:

- **Brute force:** POST requests to a login page grouped by client IP in five-minute windows with a count threshold, and the user agent can reveal the tool
- **Web shell:** requests for script file types with status 200 and both GET and POST, grouped by domain
- **DDoS:** status 503 with a very high request count per IP in a short window

In the practice scenario I investigated a spike on a web server. I found the most requested URI path, the source IP, a classification of the activity, and the tool the attacker used.

## Result

I completed all the questions in the room, including the three practice investigations on Windows, Linux, and web logs.

## Takeaways

- A SIEM saves time through centralisation, and its real value comes from correlating sources into one timeline.
- Know the key event IDs: Sysmon 1 and 3, Security 4720 and 4722, and System 7045 and 7036.
- On Linux, `auth.log` shows who got in and how they escalated, and `syslog` shows persistence through cron and services.
- Web access logs show brute force, web shells, and DDoS through request counts, status codes, and user agents.
- Always check time zones and counting details (for example repeated log messages) before trusting a result.
- A good query is narrowed step by step: start broad, then filter by host, user, IP, or time.

I connected this to the Windows and Linux Threat Detection rooms, where I read the same log sources, and to the Web Security Monitoring module, where I analysed access logs for web attacks.

## Skills

- Searching and filtering logs in Splunk with SPL
- Investigating Windows activity with Sysmon and Security and System event logs
- Investigating Linux logins, privilege escalation, and cron persistence in `auth.log` and `syslog`
- Detecting brute force, web shells, and DDoS in web access logs
- Correlating events across hosts, users, IPs, and time
- Handling time zone and log normalisation pitfalls
- Building a timeline of an attack from several log sources
