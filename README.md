# Windows Enterprise SOC & SIEM Home Lab

## Overview

This project is a virtualized Windows enterprise security lab designed to simulate basic Security Operations Center (SOC) monitoring and investigation activities.

The environment was built using Windows Server, Active Directory, Splunk Enterprise, and Splunk Universal Forwarder.

The primary objective was to build a centralized security logging environment and investigate Windows authentication activity using Splunk.

---

## Objectives

- Build a Windows enterprise environment
- Configure Active Directory and DNS
- Create users, security groups, and file shares
- Configure Group Policy
- Deploy Splunk Enterprise
- Configure Splunk Universal Forwarder
- Forward Windows Event Logs to Splunk
- Analyze Windows Security Events
- Investigate failed and successful authentication attempts
- Correlate Event IDs 4625 and 4624
- Determine whether authentication activity appeared suspicious or benign

---

## Lab Environment

### Virtualization

- VirtualBox
- Windows Server

### Windows Infrastructure

- Windows Server
- Active Directory Domain Services
- DNS
- Group Policy
- Security Groups
- File Shares

### SIEM

- Splunk Enterprise
- Splunk Universal Forwarder
- TCP 9997

### Security Telemetry

- Windows Application Logs
- Windows System Logs
- Windows Security Logs

---

## Lab Architecture

Windows Server
↓
Windows Event Logs
↓
Splunk Universal Forwarder
↓
TCP 9997
↓
Splunk Enterprise
↓
Security Event Analysis

---

# Phase 1 — Windows Enterprise Environment

The Windows Server environment was configured with:

- Active Directory
- DNS
- Security Groups
- User Accounts
- File Shares
- Group Policy

These components were used to simulate a basic enterprise Windows environment.

---

# Phase 2 — Splunk SIEM Deployment

Splunk Enterprise was deployed to collect and analyze security telemetry.

The Splunk Universal Forwarder was configured to forward:

- Windows Security Events
- Windows System Events
- Windows Application Events

The Forwarder communicated with Splunk Enterprise over TCP port 9997.

---

# Phase 3 — Windows Event Log Collection

Windows Event Log inputs were configured for:

- Security
- System
- Application

The configuration was validated using Splunk command-line tools and Windows Event Log activity.

---

# Phase 4 — SOC Investigation

## Investigation 1 — Failed Authentication

Windows Event ID 4625 was investigated.

4625 represents a failed logon attempt.

The investigation examined:

- Target username
- Source IP address
- Timestamp
- Logon type
- Target user SID

Example lab finding:

- Target account: Administrator
- Source IP: 127.0.0.1
- Logon Type: 7
- Result: Failed authentication

The activity was assessed as likely benign because the source was localhost and the activity occurred within the controlled lab environment.

---

## Investigation 2 — Successful Authentication

Windows Event ID 4624 was investigated.

4624 represents a successful logon.

The investigation examined:

- Target username
- Source IP address
- Workstation name
- Logon type
- Timestamp

A successful service logon involving the Windows Server computer account was identified.

The activity originated from 127.0.0.1 and used Logon Type 5.

The activity appeared consistent with normal Windows service activity.

---

## Investigation 3 — Administrator Authentication

Authentication activity involving the Administrator account was investigated.

The investigation identified both failed and successful authentication events.

The events were compared using:

- Timestamp
- Account
- Source IP
- Workstation
- Logon type
- Event ID

A failed authentication event was followed by a successful authentication event approximately 22 seconds later.

Additional context was reviewed before determining whether the activity represented suspicious behavior.

Because the activity originated from the local system within the controlled lab environment, it was assessed as likely benign.

---
Lessons Learned

This project demonstrated the importance of analyzing security events in context rather than treating individual alerts as confirmed incidents.

For example, Event ID 4625 indicates a failed authentication, but additional information such as:

Source IP
Account
Logon Type
Timestamp
Workstation

must be reviewed to determine whether the activity is suspicious.

The project also demonstrated how a SIEM can centralize Windows security telemetry and allow analysts to search and correlate events to identify potential security incidents.



# SPL Queries

Examples of searches used during the investigation:

```spl
"4625"
"4624"
("4624" OR "4625") "Administrator"
index=* | stats count by index, sourcetype 
