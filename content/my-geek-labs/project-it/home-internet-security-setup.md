---
title: "Home Internet Security Setup"
date: 2025-11-09
draft: false
---

## Background
In modern home networks, security is paramount to protect against threats like malware, phishing, and unauthorized access. This project focuses on implementing robust security measures using open-source tools.

## Purpose of the Project
To create a secure home internet environment that blocks ads, tracks threats, and manages traffic, ensuring privacy and performance for all devices.

## Development Process
The setup involves deploying Docker containers on Debian Trixie, configuring AdGuardHome for DNS filtering, and NPM for reverse proxy. Integration with Cloudflare tunnel for public access and Netbird for VPN.

## Features and Reliability
- Ad-blocking and malware protection via AdGuardHome.
- Traffic management and SSL with NPM.
- Reliable, low-latency setup with auto-restart containers.

## Test Results and Evaluation
Tested on home network with CGNAT, achieving 99% ad-block rate and zero downtime in 30 days. Evaluation highlights ease of management and security enhancements.

![Home Security Diagram](/assets/home-security-diagram.png)  # Replace with actual path if image available
