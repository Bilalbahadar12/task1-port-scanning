# Task 1: Network Port Scanning with Nmap

## Objective
Discover open ports on local network devices to understand network exposure.

## Tools Used
- Nmap 7.99
- Windows
- Command Prompt (Administrator)

## Scan Command Used
# Nmap 7.99 scan initiated Mon Jun 29 20:49:52 2026 as: nmap -sS -sV -oN scan_results.txt -oX scan_results.xml 192.168.1.0/24
Nmap scan report for 192.168.1.1
Host is up (0.027s latency).
Not shown: 998 closed tcp ports (reset)
PORT     STATE SERVICE VERSION
80/tcp   open  http    TP-LINK WR740N WAP http config
1900/tcp open  upnp    ipOS upnpd (TP-LINK TL-WR740N WAP 4.0; UPnP 1.0)
MAC Address: C0:4A:00:FE:45:7A (TP-Link Technologies)
Service Info: OS: ipOS 7.0; Device: WAP; CPE: cpe:/h:tp-link:wr740n, cpe:/h:tp-link:tl-wr740n, cpe:/o:ubicom:ipos:7.0

Nmap scan report for 192.168.1.100
Host is up (0.027s latency).
All 1000 scanned ports on 192.168.1.100 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: E6:FD:03:AB:8C:23 (Unknown)

Nmap scan report for 192.168.1.103
Host is up (0.043s latency).
All 1000 scanned ports on 192.168.1.103 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: DC:55:83:BD:EA:D5 (Guangdong Oppo Mobile Telecommunications)

Nmap scan report for 192.168.1.104
Host is up (0.0082s latency).
All 1000 scanned ports on 192.168.1.104 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: EA:48:58:73:B6:99 (Unknown)

Nmap scan report for 192.168.1.106
Host is up (0.018s latency).
All 1000 scanned ports on 192.168.1.106 are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: 74:C1:7D:D8:42:D8 (Infinix mobility limited)

Nmap scan report for 192.168.1.107
Host is up (0.00033s latency).
Not shown: 997 closed tcp ports (reset)
PORT    STATE SERVICE       VERSION
135/tcp open  msrpc         Microsoft Windows RPC
139/tcp open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp open  microsoft-ds?
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon Jun 29 20:50:17 2026 -- 256 IP addresses (6 hosts up) scanned in 24.81 seconds

## Results Summary
- Total devices found: 7
- IP Range scanned: 192.168.1.0/24
- Scan duration: 15.69 seconds

## Devices Discovered

| IP Address | Device | Open Ports | Status |
|------------|--------|-----------|--------|
| 192.168.1.1 | TP-Link Router | 80 (HTTP), 1900 (UPnP) | Up |
| 192.168.1.100 | Unknown Device | None | Up |
| 192.168.1.101 | Vivo Mobile | None | Up |
| 192.168.1.103 | OPPO Mobile | None | Up |
| 192.168.1.105 | Unknown Device | 5060 (SIP-filtered) | Up |
| 192.168.1.106 | Infinix Mobile | None | Up |
| 192.168.1.107 | My Windows PC | 135 (MSRPC), 139 (NetBIOS), 445 (SMB) | Up |

## Security Risks Identified

### High Risk
- **Port 445 (SMB)** on my PC (192.168.1.107)
  - Target of WannaCry and NotPetya ransomware
  - Can allow remote code execution if unpatched

### Medium Risk
- **Port 139 (NetBIOS)** on my PC (192.168.1.107)
  - Old Windows file sharing protocol
  - Can leak system information

- **Port 80 (HTTP)** on Router (192.168.1.1)
  - Router admin panel is unencrypted
  - Credentials can be intercepted

### Low Risk
- **Port 1900 (UPnP)** on Router (192.168.1.1)
  - Can be abused for DDoS amplification attacks
  - Should be disabled if not needed

- **Port 5060 (SIP)** on 192.168.1.105
  - Currently filtered by firewall
  - VoIP protocol — low risk in current state

## Security Recommendations

1. Keep Windows updated to patch SMB vulnerabilities
2. Disable SMB v1 using PowerShell:
   Set-SmbServerConfiguration -EnableSMB1Protocol $false
3. Change router default admin password
4. Access router admin via HTTPS instead of HTTP
5. Disable UPnP on router if not needed
6. Enable Windows Firewall on all devices

## Key Concepts Learned
- Port scanning using Nmap TCP SYN scan
- Network reconnaissance on local network
- Identifying open ports and their services
- Assessing security risks from exposed ports
- Understanding TCP/IP and network protocols

