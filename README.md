# Boogeyman 1 – TryHackMe Write-Up

This repository contains my write-up for the TryHackMe room **Boogeyman 1**.

The room focused on investigating a phishing attack from initial email analysis through endpoint and network evidence. I analysed the malicious email, extracted and inspected the attached LNK file, decoded the PowerShell payload, reviewed PowerShell logs, identified attacker infrastructure, and reconstructed exfiltrated data from DNS traffic.

## Skills Practiced

- Phishing email header analysis
- Thunderbird email source review
- Malicious LNK file analysis with `lnkparse`
- Base64 PowerShell payload decoding
- PowerShell script block log analysis
- JSON parsing with `jq`
- IOC and domain extraction
- C2 traffic analysis with `tshark` and Wireshark
- DNS-based exfiltration analysis
- Rebuilding exfiltrated files from hex chunks
- KeePass database recovery and review

## Tools Used

- Thunderbird
- lnkparse
- PowerShell logs
- jq
- grep / awk / sed
- base64
- tshark
- Wireshark
- xxd
- KeePass / keepass2

## Walkthrough

The full walkthrough is available here:

[boogeyman-1-tryhackme-writeup.pdf](./boogeyman-1-tryhackme-writeup.pdf)
