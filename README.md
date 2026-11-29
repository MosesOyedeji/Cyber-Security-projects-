# Project 03 — Network Scanning & Vulnerability Mapping

**Level:** Beginner | **Domain:** Network Security | **Assessment date:** 29 November 2026

## Problem statement
Unidentified assets and exposed services can increase a system's attack surface. This lab assessed a controlled virtual network to discover hosts, identify listening services, attempt OS fingerprinting, map potential risks and recommend controls.

## Tools and technologies
- Kali Linux, Linux Terminal, Nmap 7.99, TCP/IP and virtual networking
- Markdown and GitHub for documentation

## Scope and architecture
The discovery scope was 10.0.2.0/24. Kali (10.0.2.15) was both scanner and target. No separate target VM was identified. Only the 1,000 commonly used TCP ports were assessed on Kali; UDP and external reachability were not assessed.

```mermaid
flowchart TD
  A[Virtual network: 10.0.2.0/24] --- B[Gateway: 10.0.2.2]
  A --- C[Likely virtual DNS: 10.0.2.3]
  A --- D[Kali scanner and target: 10.0.2.15]
  D --- E[22 TCP: OpenSSH 10.3p1 Debian 4]
  D --- F[80 TCP: Apache 2.4.68 Debian]
```

The DNS identity is inferred; exact virtual networking mode was not independently verified.

```mermaid
flowchart LR
 A[Network configuration] --> B[Host discovery] --> C[Port scan] --> D[Version detection] --> E[OS fingerprinting] --> F[Risk mapping] --> G[Mitigation recommendations]
```

## Implementation and screenshots
Screenshots are original lab evidence with selected personal/network identifiers redacted for publication.

### 1. Network configuration
```bash
ip addr
ip route
```
Kali uses eth0, IPv4 10.0.2.15/24, and default gateway 10.0.2.2.

![Network configuration](screenshots/01a-network-configuration.png)
![Routing table](screenshots/01b-routing-table.png)

### 2. Host discovery
```bash
sudo nmap -sn 10.0.2.0/24 -oN host-discovery.txt
```
256 addresses assessed; three hosts responded (10.0.2.2, 10.0.2.3, 10.0.2.15) in 3.01 seconds.

![Host discovery](screenshots/02-network-discovery.png)

### 3. Port scanning
```bash
sudo nmap 10.0.2.15 -oN port-scan.txt
```
Two open TCP ports (22 and 80), 998 filtered, zero reported closed. Duration 5.45 seconds.

![Port scanning](screenshots/03-port-scanning.png)

### 4. Service and version detection
```bash
sudo nmap -sV 10.0.2.15 -oN service-detection.txt
```
OpenSSH 10.3p1 Debian 4 (protocol 2.0) and Apache httpd 2.4.68 (Debian) were reported. Duration 11.95 seconds.

![Service detection](screenshots/04-service-detection.png)

### 5. OS fingerprinting
```bash
sudo nmap -O 10.0.2.15 -oN os-detection.txt
```
Linux fingerprints were suggested, but no exact match was found. Nmap warned that no closed port was available for reliable fingerprinting. Network distance: 0 hops. Duration 12.30 seconds.

![OS detection](screenshots/05-os-detection.png)

## Risk analysis and recommendations
The following are provisional risk hypotheses, not verified vulnerabilities. Priorities are suggested for investigation rather than final severity scores.

| ID | Observed finding | Potential risk | Suggested priority | Recommended mitigation |
|---|---|---|---|---|
| R01 | TCP 22 / SSH open | Unauthorised remote access if authentication or access restrictions are weak | Medium | Verify business need, restrict source access, use key-based authentication where appropriate |
| R02 | TCP 80 / HTTP open | Sensitive information may be transmitted without TLS | Medium | Use HTTPS if sensitive data is handled; disable unused HTTP service |
| R03 | OpenSSH and Apache versions identified | Unpatched or misconfigured software could be exploitable | Medium | Verify installed package versions, vendor security advisories and configuration; patch if required |
| R04 | OS fingerprint inconclusive | Incomplete asset identification | Low | Verify locally with os-release and uname |
| R05 | 998 TCP ports filtered | Reduced assessment visibility | Low | Review intended firewall policy and document scan limitations; retain necessary filtering |

## Key security learnings
- Host discovery supports asset inventory but does not prove all assets were detected.
- Open ports reveal accessible services, not confirmed vulnerabilities.
- Service detection helps direct vulnerability research; banners alone do not establish patch status.
- Filtered is not equivalent to closed. Filtering can limit OS fingerprinting accuracy.
- Self-scanning does not establish reachability from other devices or the internet.
- Risk depends on exposure, authentication, configuration, patching and asset criticality.
- Recommended controls include least privilege, secure authentication, encryption, patching and service minimisation.

## Conclusion and limitations
The scanning objectives were completed and potential risks were mapped with recommendations. No CVE was validated, no mitigation was implemented and no post-remediation scan was performed. Raw Nmap text files remain on the lab machine if successfully saved; they are not included in this package because they were not supplied. Only screenshots are included as scan evidence.

## GitHub link
Pending publication: `https://github.com/YOUR-USERNAME/03-network-scanning-vulnerability-mapping`
