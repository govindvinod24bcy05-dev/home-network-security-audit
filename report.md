# Home Network Security Audit

## Objective

To identify devices and potential security vulnerabilities in a home network.

## Tools Used

- Kali Linux
- Nmap

## Network Discovery

Command used:

nmap -sn 192.168.1.0/24

Discovered devices:

192.168.1.1 – Router  
192.168.1.5 – Laptop  
192.168.1.12 – Mobile device

## Port Scan

Command used:

nmap -sV 192.168.1.1

Open Ports:

22/tcp – SSH  
80/tcp – HTTP  
443/tcp – HTTPS

## Security Risks

1. SSH service exposed
2. Web management interface available

## Recommendations

- Disable remote SSH access
- Use strong router credentials
- Update router firmware
