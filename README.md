# Internship-Day-1-Task-Network-Scanning
 Task1: add Nmap scan results, HTML, pcap, README
Task Overview

Goal: Scan your local network for open ports using Nmap and optionally analyze results with Wireshark.

Key Concepts:

Port scanning

TCP SYN scan

Network reconnaissance

Identifying open ports and vulnerabilities

Environment :

Operating System: Parrot OS

Tools: Nmap, Wireshark/Tshark ( Optional)

scan time : 14 hosts up) scanned in 157.19 seconds

Network Range Scanned: 192.168.1.0/24

How am I Approaching  the Task (Step-by-Step Idea)

1️⃣ Setup

Install Nmap:

sudo apt install nmap     # For Linux (Kali/Ubuntu)

or download from nmap.org/download

.Find your IP range:

ip addr show | grep inet

or
ipconfig    # on Windows

Example range: 192.168.1.0/24.

Step 2 : Scan Your Local Network

Perform a TCP SYN scan (stealth scan):

ip -4 -o addr show scope global

sudo nmap -sS -sV -O 10.68.55.0/24 -oN scan_results.txt -oX scan_results.xml

xsltproc scan_results.xml -o scan_results.html

timeout 30s tshark -i eth0 -w ~/nmap_capture.pcap

| IP Address    | Open Ports | Services         | Risk / Notes                              |
|---------------|------------|-----------------|------------------------------------------|
| 192.168.1.12  | 53         | dnsmasq 2.51    | DNS service open on phone; minimal risk for internal network, but avoid exposing externally |
| 192.168.1.56 | 22         | OpenSSH 10.0p2  | SSH open on Linux host; ensure strong passwords or key-based authentication |
