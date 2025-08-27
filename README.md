# PortSweep-Recon
A high-speed network reconnaissance project designed for rapid port discovery and service enumeration. PortSweep Recon leverages the power of Masscan to efficiently scan large IP ranges and quickly identify open ports, providing critical first intelligence for penetration testing, security assessments, and network audits.

Features
Blazing Fast Scans: Utilizes Masscan, the Internet-scale port scanner, for asynchronous, high-throughput SYN stealth scanning.

Flexible Targeting: Scan individual IPs, entire subnets, or custom IP ranges.

Customizable Port Range: Define specific ports (-p 22,80,443), consecutive ranges (-p 1-1000), or scan all 65,535 ports.

Adjustable Rate Control: Fine-tune the packet rate (--rate) to balance speed and network stealth.

Clear Output: Parses and presents discovered open ports in a clean, actionable format.

Service Inference: Maps common port numbers to their likely services (e.g., 22/tcp -> SSH, 80/tcp -> HTTP).

Installation & Prerequisites
PortSweep Recon requires masscan to be installed on your system.

Install Masscan:
On Kali Linux / Debian-based systems:

bash
sudo apt update && sudo apt install masscan
On Arch-based systems:

bash
sudo pacman -S masscan
Compiling from source (recommended for latest features):

bash
git clone https://github.com/robertdavidgraham/masscan.git
cd masscan
make
sudo make install
Clone this Repository:

bash
git clone https://github.com/your-username/PortSweep-Recon.git
cd PortSweep-Recon
Usage
The core functionality is built on the Masscan command. This project provides optimized command templates and output parsing.

Basic Scan
Scan a single IP across the most common 100 ports.

bash
sudo masscan 192.168.14.129 -p 1-100 --rate 500
sudo: Required to create raw packets for SYN scanning.

192.168.14.129: The target IP address.

-p 1-100: The port range to scan.

--rate 500: The number of packets per second to send.

Advanced Examples
Scan a subnet for top web ports:

bash
sudo masscan 192.168.14.0/24 -p 80,443,8000-8100,8080 --rate 1000
Perform a comprehensive scan of all TCP ports on a target:

bash
sudo masscan 192.168.1.100 -p 0-65535 --rate 5000
Save results to a file:

bash
sudo masscan 192.168.14.129 -p 1-1000 --rate 500 -oX scan_results.xml
Example Output
text
Starting masscan 1.3.2 at 2025-08-26 15:20:53 GMT
Initiating SYN Stealth Scan
Scanning 1 hosts [100 ports/host]
Discovered open port 53/tcp on 192.168.14.129   # DNS
Discovered open port 23/tcp on 192.168.14.129   # Telnet
Discovered open port 80/tcp on 192.168.14.129   # HTTP
Discovered open port 21/tcp on 192.168.14.129   # FTP
Discovered open port 25/tcp on 192.168.14.129   # SMTP
Discovered open port 22/tcp on 192.168.14.129   # SSH
rate: 0.00-kpps, 100.00% done, found=6
Project Script
For easier use, you can create a wrapper script like portsweep.sh.

bash
#!/bin/bash

# portsweep.sh - A simple wrapper for PortSweep Recon
TARGET=$1
RATE=1000

echo "[+] Starting PortSweep Recon against $TARGET"
sudo masscan $TARGET -p 1-1000 --rate $RATE
Make it executable and run it:

bash
chmod +x portsweep.sh
./portsweep.sh 192.168.14.129
Common Ports & Services
The scan often reveals classic services, providing immediate insight into a system's function:

21/tcp: FTP (File Transfer Protocol)

22/tcp: SSH (Secure Shell)

23/tcp: Telnet (Unencrypted remote login)

25/tcp: SMTP (Email sending)

53/tcp: DNS (Domain Name System)

80/tcp: HTTP (Web traffic)

⚠️ Disclaimer & Legal Notice
This tool is intended for security professionals and researchers to use only on networks and systems they own or have explicit, written permission to test.

Unauthorized port scanning is illegal in many jurisdictions. It can be considered a hostile act or a prelude to an attack.

Always obtain permission before scanning any network that is not your own.
The authors and contributors of PortSweep Recon are not responsible for any misuse or damage caused by this tool.

Use this tool responsibly and ethically.
