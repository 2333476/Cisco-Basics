# Cisco Packet Tracer Basics

This project explores the fundamentals of Cisco networking using Cisco Packet Tracer.  
It demonstrates how local area networks (LANs), routers, and servers interact to form a complete network.  

The lab simulates a multi-LAN environment where different services (DHCP, DNS, HTTP) are configured,  
dynamic routing is enabled, and traffic is controlled using Access Control Lists (ACL).

---

## Overview of the Network

- Multiple LANs connected via routers  
  Each LAN has its own subnet and is connected to a central router.  
  Routers use dynamic routing (RIP) to automatically exchange routes and maintain connectivity.  

- DHCP server with relay  
  Instead of assigning IP addresses manually, a central DHCP server dynamically assigns IPs to all PCs.  
  Routers use `ip helper-address` to forward DHCP requests from other subnets to the server.  

- DNS + HTTP server to simulate web access  
  A DNS server resolves domain names (e.g. `www.monprojet.com`) to IP addresses.  
  An HTTP server hosts a simple webpage that clients in the LAN can access.  

- Access Control Lists (ACL)  
  ACLs are configured on routers to control which LANs can access certain services.  
  For example, LAN1 may be allowed to access the web server, while LAN2 is restricted.  

---

## Packet Flow (Simplified)

1. A PC in LAN1 boots up and sends a DHCP Discover broadcast.  
   - The request is forwarded by the router to the central DHCP server.  
   - The DHCP server assigns an IP, subnet mask, default gateway, and DNS.  

2. The PC opens a browser and types `www.monprojet.com`.  
   - The PC queries the DNS server to resolve the domain name into an IP address.  
   - The DNS server replies with the web server's IP.  

3. The PC then sends an HTTP request to the web server.  
   - The packet travels through the router.  
   - If ACL rules allow it, the packet is delivered to the HTTP server, which responds with the webpage.  

4. If ACL rules deny access (e.g., from LAN2), the packet is dropped at the router.  

---

## Technologies Covered

- Subnetting and IP addressing  
- Dynamic routing (RIP)  
- Router configuration (inside/outside interfaces)  
- DHCP setup with relay (`ip helper-address`)  
- DNS and HTTP server configuration  
- ACLs for network security  
- Basic simulation of Internet access  

---

## Files

- `multi-lan-network.pkt` → Cisco Packet Tracer project file

---

## How to Use

1. Open the `.pkt` file in Cisco Packet Tracer.  
2. Start the simulation.  
3. Try:  
   - Pinging between PCs across different LANs.  
   - Requesting IP addresses automatically via DHCP.  
   - Typing `www.monprojet.com` in a client browser to test DNS + HTTP.  
   - Observing ACL restrictions by testing from different LANs.  

---

This lab is a practical introduction to Cisco networking concepts and shows how different services interact in a simulated environment.  
It goes beyond static routing by using dynamic routing (RIP) to make the network scalable.  
