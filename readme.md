# SOC Home Lab – Threat Detection & Incident Investigation

## Project Overview
A hands-on Security Operations Center (SOC) home lab built to practice endpoint monitoring, authentication-failure detection, alert investigation, and security documentation using Wazuh SIEM.

## Lab Architecture
- **SIEM:** Wazuh 4.14.11
- **Manager, Indexer & Dashboard:** Docker on Windows 11
- **Windows Endpoint:** Windows 11 with Wazuh Agent
- **Linux Endpoint:** Kali Linux in VirtualBox with Wazuh Agent

## Objectives
- Centralize Windows and Linux security logs.
- Detect failed authentication attempts.
- Investigate alerts using timestamps, rule IDs, and event details.
- Document findings in an incident investigation report.

## Detection Results

### Windows 11
- Alert: Logon Failure – Unknown user or bad password
- Rule ID: `60122`
- Severity Level: `5`

### Kali Linux
- Alert: SSH authentication failed
- Rule ID: `5760`
- Severity Level: `5`
- Additional related rules: `5503` and `5557`

## Investigation Summary
Controlled lab testing generated failed authentication events on both endpoints. Wazuh collected the events and displayed them in its centralized Events dashboard.

The findings demonstrate basic SIEM log collection, authentication-failure detection, and cross-platform event investigation. These controlled tests do not establish that an actual attack or compromise occurred.

## Evidence
Screenshots are stored in the `screenshots/` directory.

## Report
See [`reports/Incident-Investigation-Report.md`](reports/Incident-Investigation-Report.md) for the investigation report.

## Skills Practiced
- Wazuh SIEM
- Windows Security Event Logs
- Linux authentication logs
- SSH and PAM
- Alert investigation and event correlation
- Incident documentation

## Disclaimer
This project was conducted in a controlled personal lab environment for educational and defensive cybersecurity practice.
