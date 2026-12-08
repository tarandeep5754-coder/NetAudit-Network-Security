Network Reconnaissance and Port Scanning Audit using Nmap and Wireshark
# Network Reconnaissance & Port Scanning Audit

## Project Overview
This project focuses on basic network reconnaissance and packet analysis using Nmap and Wireshark. The practical was performed on my own computer to understand open ports, network services, and encrypted network traffic.

## Objectives
- Identify open TCP ports using Nmap.
- Understand services running on open ports.
- Capture network packets using Wireshark.
- Analyze TCP and TLS traffic.
- Understand basic network security risks.

## Tools Used
- **Nmap:** Network scanning and port identification.
- **Wireshark:** Network packet capture and analysis.
- **Windows PowerShell:** Executing scanning commands.

## Practical Implementation

### 1. Nmap Scanning
Command used:
```bash
nmap -sS 127.0.0.1
```

Open ports identified:

| Port | Service |
|---|---|
| 135 | MSRPC |
| 445 | Microsoft-DS |
| 1001 | Webpush (service guess) |
| 9080 | GLRPC (service guess) |

### 2. Wireshark Analysis
- Captured network traffic through the Wi-Fi interface.
- Applied the TCP display filter.
- Observed TCP communication and TLS 1.3 traffic.
- Observed encrypted application data.

## Project Evidence
Screenshots and scan results are included in the project folders.

## Security Observations
- Unnecessary open ports should be reviewed.
- Windows services should be properly secured.
- Encrypted communication helps protect transmitted data.
- Regular network monitoring improves security.

## Conclusion
This project provided practical knowledge of network scanning, port identification, packet capture, and encrypted network communication using Nmap and Wireshark.

## Scope
All scanning was performed on my own local computer for educational purposes.
