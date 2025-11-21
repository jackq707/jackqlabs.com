---
title: "JackQLabs - Home Server Setup"
date: 2025-11-09
draft: false
slug: "my-home-server-setup"
---

### JackQLabs Home Server Components Overview

### The Hardware
For my home server, I rely on the Lenovo ThinkCentre M70q i7-13700T, equipped with 16GB RAM and a 2.5TB SSD. This compact powerhouse delivers enterprise-level performance and remarkable reliability, making it the perfect fit for both a dedicated home server and an everyday workstation. Its ability to handle demanding workloads smoothly, efficient use of space, and straightforward upgrade options make it a future-proof choice for any tech enthusiast.

### Operating System
My operating system of choice is Debian Trixie 13. Engineered for stability and reliability, Debian Trixie excels in providing consistent performance and strong security—both crucial for a home server environment. As a daily driver, it offers a fast, predictable user experience, supports modern hardware seamlessly, and simplifies even the most complex tasks.

### Home Server Apps
When designing and operating my home server, there are a few principles I always follow. First, I am committed to using only open-source and free applications. Equally important, for easier management and maintenance, I deploy each service in its own Docker container—ensuring isolation, flexibility, and hassle-free updates.

Here are some of the core applications powering my server, with brief explanations for each:​

- AdGuardHome acts as the DNS resolver, delivering network-wide ad blocking and protecting all connected devices from malware and trackers.
- Nginx Proxy Manager provides secure reverse proxying, automated SSL certificate management, and efficient backend traffic routing.
- Cloudflared enables secure, remote access to self-hosted services by creating encrypted tunnels, making your server's resources accessible from anywhere without needing port forwarding or exposing your home IP address.​
- Netbird is a modern, open-source WireGuard-based VPN platform that lets you connect and manage remote devices easily, ensuring private, peer-to-peer encrypted connections across your network.
- OwnCloud offers reliable cloud storage and file synchronization, allowing you to store, access, and share documents securely from any device on your network.
- Prometheus and Grafana handle performance monitoring and data visualization so you can track server health and usage effortlessly.
- Hugo is a fast static site generator that powers this website, making publishing seamless and efficient.

And many more utilities designed to expand capability and streamline every workflow.


### Home Server - High Level Design Diagram
To simplify access to services and applications on my home server—what I call the frontend—I’ve divided it into two access types: private and public. For a clearer understanding, see the design diagram below.

<div style="text-align: center; margin-top: 20px;">
  <img src="/images/jackqlabs-frontend.png" alt="Frontend Diagram" style="width: 100%; max-width: 800px; height: auto; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
  <p><em>Frontend Setup</em></p>
 

For the section that delivers services and applications —my so-called backend— I’ve implemented a design outlined in the following diagram.
  <img src="/images/jackqlabs-backend.png" alt="Backend Diagram" style="width: 100%; max-width: 800px; height: auto; border: 1px solid #ddd; border-radius: 8px;">
  <p><em>Backend Setup</em></p>
</div>


### Mount The Home Server in a Mini Server Rack
To maintain a clean and organized workspace, as well as to optimize cabling and connectivity among the components used in JackQLabs studio, I decided to mount the home server in a compact server rack. For this setup, I chose the DeskPi Rackmate T0. I will share a separate article detailing the installation process and customization of the 3D-printed brackets I used. To wrap up this article, I’m sharing the final result of the home server setup through a photo and video, which you can find below.

{{% video src="/videos/Front-Side.mp4" caption="Front View" %}}

{{% video src="/videos/Back-Side.mp4" caption="Rear View" %}}
