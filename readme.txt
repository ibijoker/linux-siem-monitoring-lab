# 🛡️ Ubuntu Splunk SOC Home Lab

## 📌 Project Overview
This project demonstrates a basic Security Operations Center (SOC) home lab built using Ubuntu and Splunk Enterprise. The goal of this lab is to simulate real-world log monitoring, detect suspicious activities such as brute-force attacks, and build foundational SIEM (Security Information and Event Management) skills.

---

## 🎯 Objective
- Deploy Splunk Enterprise on Ubuntu
- Ingest system and authentication logs
- Simulate basic cyber attacks (e.g., SSH brute force)
- Detect and analyze security events
- Create basic detection rules and dashboards
- Develop SOC analyst skills in log analysis and threat detection

---

## 🧰 Tools & Technologies Used
- Ubuntu Server (Linux OS)
- Splunk Enterprise (SIEM Tool)
- SSH Service (for authentication logs)
- Syslog
- Kali Linux (for optional attack simulation)
- SPL (Search Processing Language)

---

## 🏗️ Lab Architecture
The lab consists of:

- Ubuntu Server running Splunk Enterprise
- Log sources (auth logs, syslogs)
- Attack simulation machine (optional Kali Linux)
- Splunk dashboards for visualization and monitoring

📌 Architecture Diagram:
(Add your architecture image here → `architecture/lab-diagram.png`)

---

## 📥 Log Ingestion Setup
Logs collected from:
- `/var/log/auth.log`
- `/var/log/syslog`

Configured using Splunk Universal Forwarder / input configuration.

Example configuration:
[monitor:///var/log/auth.log]
disabled = false
index = linux
sourcetype = linux_secure





---

## ⚔️ Attack Simulation

### SSH Brute Force Simulation
Multiple failed login attempts were generated using incorrect SSH credentials to simulate brute-force attacks.

Example logs:
```

Failed password for invalid user admin from 192.168.1.10 port 22 ssh2
Failed password for root from 192.168.1.10 port 22 ssh2
