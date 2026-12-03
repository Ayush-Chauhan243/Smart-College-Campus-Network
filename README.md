# Smart College Campus Network

A Cisco Packet Tracer networking project that simulates a college campus network with separate departments, centralized network services, inter-VLAN routing and access control.

## Project Overview

The network represents three campus departments:

- Computer Science and Engineering (CSE)
- Information Technology (IT)
- Administration (ADMIN)

It uses VLAN segmentation to separate departmental traffic while allowing controlled communication through a central router.

## Technologies Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switches
- VLAN Configuration
- Router-on-a-Stick
- DHCP
- DNS
- HTTP
- Extended Access Control Lists (ACL)

## Network Configuration

| Department / Network | VLAN | Network Address | Default Gateway |
|---|---:|---|---|
| CSE | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 |
| ADMIN | 30 | 192.168.30.0/24 | 192.168.30.1 |
| SERVER | 40 | 192.168.40.0/24 | 192.168.40.1 |

## Features

- Department-wise network segmentation using VLANs.
- Inter-VLAN routing using router subinterfaces.
- Automatic IP assignment through DHCP.
- DNS configuration using `www.college.local`.
- HTTP-based college homepage hosted on the server.
- Extended ACL to block traffic initiated from CSE toward ADMIN while permitting other IP traffic.

## Testing

The project includes connectivity testing between departments, server access, DNS resolution, HTTP access and ACL-based traffic restriction.

## Project Files

- `Smart_College_Campus_Network.pkt` – Cisco Packet Tracer project.
- `Smart_College_Campus_Network_Project_Report.pdf` – Project documentation.
- `Screenshots/` – Network topology and configuration evidence.

## How to Run

1. Install Cisco Packet Tracer.
2. Download the `.pkt` project file.
3. Open it in Cisco Packet Tracer.
4. Inspect the topology and device configurations.

## Author

Ayush Chauhan

B.Tech – Computer Science and Engineering
