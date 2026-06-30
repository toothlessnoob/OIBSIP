# Basic Network Scanning with Nmap

## Objective
Perform a network scan against a local virtual machine using Nmap to
identify open ports, running services, and the host operating system,
then document and analyze the security implications of the findings.

## What is Nmap?
Nmap (Network Mapper) is a free, open-source tool used to discover hosts
and services on a computer network. It works by sending specially
crafted packets to a target and analyzing the responses to determine
which ports are open, what services are running on them, what versions
of those services are in use, and (with reasonable accuracy) what
operating system the target is running.

## Why Network Scanning Matters
Network scanning is a foundational step in cybersecurity work. Before a
system can be defended, its exposed attack surface needs to be
understood: which services are reachable, whether they're outdated or
misconfigured, and whether they represent unnecessary risk. Security
teams use tools like Nmap proactively (to harden systems before
attackers find weaknesses) and penetration testers/red teams use it to
simulate how an attacker would map out a target during reconnaissance.

## Ethical Use Guidelines
- Only scan systems you own or have explicit written permission to test.
- Unauthorized scanning of systems you don't own or control is illegal
  in most jurisdictions, including under cybercrime/digital security
  laws in Bangladesh and similar legislation elsewhere.
- This project was performed entirely within a local, isolated lab
  environment using virtual machines under my own control. No external,
  public, or production systems were scanned.

## Lab Environment
- Attacker/scanner machine: Kali Linux (VirtualBox VM), IP 192.168.149.128
- Target machine: Local VM on the same private network, IP 192.168.2.211
- Both machines were isolated on a private/host-only virtual network

## Installation Steps
Nmap comes pre-installed on Kali Linux. Verified the installed version
with:
```
nmap --version
```
Output confirmed Nmap version 7.99 was already installed and working,
so no separate installation step was required. (On non-Kali systems,
Nmap can be installed with `sudo apt install nmap` on Debian/Ubuntu, or
downloaded from nmap.org for Windows/macOS.)

## Scans Performed
1. **Basic scan** — `nmap 192.168.2.211`
   Identifies open ports and best-guess service names.
2. **Service version scan** — `nmap -sV 192.168.2.211`
   Identifies the specific software and version running on each open
   port for more accurate analysis.
3. **OS detection scan** — `sudo nmap -O 192.168.2.211`
   Attempts to fingerprint the target's operating system based on
   network stack behavior. Requires root privileges for raw packet
   access.

## Key Findings (summary)
The target machine exposed 9 open TCP ports, including classic Windows
networking services (135, 139, 445 — historically linked to major
exploits like EternalBlue/WannaCry) and several VMware-related
management ports (902, 912, 2179), indicating the target is itself a
Windows virtual machine. One port (12345) is associated with the
NetBus backdoor trojan and was flagged for manual investigation. Full
port-by-port analysis is in `nmap_scan_results.txt`.

## Files in This Repository
- `nmap_scan_results.txt` — Full raw scan output for all three scans,
  plus a structured, port-by-port security analysis
- `screenshots/` — Terminal screenshots proving each scan was actually
  run (installation check, basic scan, service scan, OS detection scan,
  and supporting evidence)

## Tools Used
- Nmap 7.99
- Kali Linux (VirtualBox VM)
- VirtualBox (host-only networking for lab isolation)
