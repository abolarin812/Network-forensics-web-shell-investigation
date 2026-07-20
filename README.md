# Network Forensics: Web Shell Attack Investigation

## Overview

This repository contains the incident report for a network forensics training exercise based on a simulated web server compromise. The objective was to analyze a packet capture file, reconstruct the full attack sequence, and document findings in a formal SOC incident report.

## Scenario

A production web server was compromised through an unrestricted file upload vulnerability. The attacker uploaded a PHP reverse shell, established remote access, and exfiltrated sensitive system files.

## Investigation Objectives

- Identify the geographical origin of the attack
- Determine the attacker's tooling from network traffic
- Identify the malicious file uploaded and where it was stored
- Reconstruct the reverse shell session and commands executed
- Identify the file targeted for exfiltration

## Tools Used

- Wireshark (packet analysis)

## Key Findings

- Attack origin: Tianjin, China (117[.]11[.]88[.]124)
- Technique: Double extension file upload bypass
- Web shell: image.jpg.php uploaded to /reviews/uploads/
- Post-exploitation: Remote command execution via reverse shell on port 8080
- Exfiltration: /etc/passwd transmitted to attacker over port 443

## Files

- 📄 Full SOC incident report — [View the Operation Shadow Drop Incident Report](./Operation%20Shadow%20Drop%20Incident%20Report.pdf)

## Disclaimer

This is a training exercise conducted in a controlled environment. The packet capture was provided as part of an independent forensics program. No real systems were involved.
