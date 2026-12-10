# Task 1: Local Network Port Scan with Nmap

## Objective
Discover open ports on devices in my local network to understand network exposure.

## Tools
Nmap 7.993 (TCP SYN scan)

## Method
1. Installed Nmap.
2. Found my IP range with `ipconfig`: IPv4 10.157.24.46, mask 255.255.255.0, so the range is 10.157.24.0/24.
3. Ran: `nmap -sS 10.157.24.0/24 -oN scan_results.txt`
4. Saved the output as `scan_results.txt`.

## Results
256 IP addresses scanned, 2 hosts up, in about 14 seconds.

| Host | Role | Open ports |
|------|------|-----------|
| 10.157.24.71 | Gateway (router/hotspot) | 53/tcp (DNS) |
| 10.157.24.46 | My laptop | 80/tcp (HTTP), 135/tcp (MSRPC), 139/tcp (NetBIOS), 445/tcp (SMB) |

## Services
- 53 (domain): DNS name resolution
- 80 (http): unencrypted web traffic
- 135 (msrpc): Windows remote procedure calls
- 139 (netbios-ssn): legacy Windows file/printer sharing
- 445 (microsoft-ds): SMB file sharing

## Security Risks
- 445 (SMB): has been exploited by attacks like WannaCry/EternalBlue if unpatched.
- 139 and 135: expose Windows information and can be abused for enumeration and remote attacks.
- 80 (HTTP): traffic is not encrypted and can be sniffed. An unexpected web server may be a misconfiguration.
- Open DNS on the gateway can be abused for amplification attacks if exposed to the internet.

## Mitigation
- Keep Windows Firewall enabled and set the network profile to Public.
- Turn off file and printer sharing and disable SMBv1.
- Stop any service that is not needed.
- Keep the OS updated.

## Files
- `scan_results.txt`: raw Nmap output
