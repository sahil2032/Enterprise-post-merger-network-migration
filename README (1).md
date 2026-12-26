<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Simulate a Post-Merger Network Migration

**Project Link:** [View Project](https://nextwork.ai/projects/b84d6648-e143-4526-8650-c774fca93b64)

**Author:** Sahil Sawant

---

![](https://nextwork.ai/sahil-sawant/uploads/b84d6648-e143-4526-8650-c774fca93b64_zfqy6eoi)

## Simulating a Post-Merger Network Migration

### Project overview and engineering role

In this project, I'm simulating the role of a Junior Network Engineer because I want to gain practical experience in designing, configuring, securing, and troubleshooting an enterprise network during a post-merger migration.

## Building the Multi-Site Network Topology

### Staging devices and cabling

In this step, I'm setting upstatic routing on the HQ and Branch routers so that I can establish communication between both office networks through the ISP router and prepare the WAN connection for the site-to-site IPsec VPN tunnel.

![Building the Multi-Site Network Topology](https://nextwork.ai/sahil-sawant/uploads/b84d6648-e143-4526-8650-c774fca93b64_e3108hdy)

### Simulating the public internet with an ISP router

establish a site-to-site IPsec VPN tunnel between headquarters and the branch office over the WAN connection.

## Segmenting Departments with VLANs

### Configuring VLANs and switch ports at both sites

In this step, I'm configuring Router-on-a-Stick inter-VLAN routing so that each site can allow communication between different VLANs (HR and Engineering) through a single physical router interface using 802.1Q subinterfaces.

![Segmenting Departments with VLANs](https://nextwork.ai/sahil-sawant/uploads/b84d6648-e143-4526-8650-c774fca93b64_h14kkqid)

### Why consistent VLAN numbering matters across sites

Both sites use the same VLAN numbers because VLAN IDs have only local significance within a Layer 2 network.

## Enabling Inter-VLAN Routing with Router-on-a-Stick

### Configuring 802.1Q sub-interfaces for department communication

In this step, I'm configuring 802.1Q subinterfaces on the HQ and Branch routers, assigning IP addresses and default gateways to all PCs, and verifying inter-VLAN connectivity so that HR and Engineering departments at each site can communicate through their respective routers.

![Enabling Inter-VLAN Routing with Router-on-a-Stick](https://nextwork.ai/sahil-sawant/uploads/b84d6648-e143-4526-8650-c774fca93b64_fmkeygmc)

### Understanding why VLANs require a router to communicate

Devices in different VLANs need a router because each VLAN belongs to a separate broadcast domain and requires Layer 3 routing to communicate with devices in other VLANs.

## Connecting Sites Over a Simulated WAN

### Configuring WAN interfaces and static routing

In this step, I'm configuring WAN interfaces and static routes on the HQ, Branch, and ISP routers so that the two sites can communicate with each other over the simulated ISP network before establishing the site-to-site IPsec VPN tunnel.

### Verifying interface status on HQ-Router

I can see interfaces GigabitEthernet 0/0 and GigabitEthernet 0/1 with status up/up, indicating that the physical links are active and the interfaces are operational.

## Establishing a Site-to-Site IPsec VPN Tunnel

### Configuring AES-256 encrypted tunnel between HQ and Branch

In this step, I'm configuring site-to-site IPsec VPN between the HQ and Branch routers so that traffic between the two office networks can be securely encrypted and transmitted over the simulated ISP network.

### Defining and mirroring interesting traffic with access lists

Access-list 100 defines interesting traffic that should be encrypted and sent through the site-to-site IPsec VPN. It must be mirrored on both HQ and Branch routers because IPsec requires matching traffic selectors: the source and destination networks on one router must be reversed on the other router so both ends identify the same traffic for encryption and decryption.

## Enforcing Post-Merger Security Policies with ACLs

![Enforcing Post-Merger Security Policies with ACLs](https://nextwork.ai/sahil-sawant/uploads/b84d6648-e143-4526-8650-c774fca93b64_jo7rr534)

### Verifying cross-department access restrictions

In this project extension, I tested connectivity by pinging 192.168.30.10 (Branch HR PC) from 192.168.20.10 (HQ Engineering PC) and the results were unsuccessful because the MERGER-SECURITY ACL blocked the traffic as intended. I also tested connectivity from 192.168.10.10 (HQ HR PC) to 192.168.30.10 (Branch HR PC) to verify that permitted traffic could communicate successfully.

## Project Reflection and Key Takeaways

### Tools and concepts mastered

The key tools I used include Cisco Packet Tracer, Cisco IOS CLI, PC Command Prompt, and GitHub. Key concepts I learnt include VLAN segmentation, Router-on-a-Stick inter-VLAN routing, 802.1Q encapsulation, static routing, WAN connectivity, extended ACL configuration, access control, network troubleshooting, and enterprise network design.

### Time investment and challenges

This project took me approximately 2 hrs to complete. The most challenging part was troubleshooting WAN connectivity and configuring static routes across the HQ, ISP, and Branch routers, followed by implementing and verifying extended ACL rules to restrict unauthorized communication between departments.

I did this project today to learn how to design, configure, secure, and troubleshoot a multi-site enterprise network using Cisco Packet Tracer. Another skill I want to learn is network automation using Python, Netmiko, and REST APIs to automate network configuration and monitoring tasks.
