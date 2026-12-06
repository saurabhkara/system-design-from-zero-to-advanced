# Day 01 – Introduction to System Design

## What is System Design?

System Design is the process of planning and designing different components of a software application and defining how they work together to build a complete, reliable, secure, and scalable system.

## Nine Core Principles of System Design

### 1. Scalability (Load)
Scalability is the ability of a system to handle increasing numbers of users, requests, and workloads without degrading its performance. It can be achieved through vertical or horizontal scaling.

### 2. Performance (Latency)
Performance measures how efficiently a system processes requests, while latency measures the time taken to respond to a request. A good system aims to provide fast response times and high throughput.

### 3. Availability
Availability is the ability of a system to remain operational and accessible whenever users need it. Redundancy and failover mechanisms help minimize downtime.

### 4. Reliability (Fault Tolerance)
Reliability is the ability of a system to perform correctly and consistently over time. Fault tolerance allows a system to continue operating even when some components fail.

### 5. Consistency
Consistency ensures that users receive accurate and up-to-date data across different parts of a system. It defines how data changes are reflected across multiple servers or database nodes.

### 6. Durability
Durability ensures that once data is successfully saved, it remains stored even after system crashes, failures, or restarts. Backups and persistent storage help protect data from loss.

### 7. Security
Security protects systems and user data from unauthorized access, attacks, and data breaches. Authentication, authorization, encryption, and secure communication are important security practices.

### 8. Cost Efficiency
Cost efficiency focuses on designing and operating systems while making effective use of infrastructure and resources. The goal is to balance performance, scalability, reliability, and operational costs.

### 9. Maintainability
Maintainability is the ability to easily understand, modify, debug, and extend a system over time. Clean code, modular architecture, documentation, and automated testing improve maintainability.

## Key Takeaway

A good system design balances all nine principles to build applications that are scalable, performant, available, reliable, secure, cost-effective, and easy to maintain.


# Day 02 – Understanding How the Internet Works 🌐

## 1. What is the Internet?

The Internet is a global network of interconnected devices that communicate and exchange information using standardized communication protocols. It allows computers, servers, and other devices to share data across the world.

## 2. How Do Devices Connect to Each Other?

Devices connect to the internet through networks using networking equipment such as routers, switches, and modems. They communicate using protocols like TCP/IP to send and receive data.

## 3. What is an IP Address?

An IP (Internet Protocol) address is a unique logical address assigned to a device or network interface to identify it and enable communication across networks. It helps data reach the correct destination.

## 4. What is DNS (Domain Name System)?

DNS works like the phonebook of the internet. It translates human-readable domain names (e.g., google.com) into IP addresses that computers use to locate servers.

## 5. How Does a Domain Name Connect to an IP Address?

When a user enters a domain name in a browser, DNS resolves that domain name to its corresponding IP address. The browser then uses that address to establish communication with the destination server.

## 6. How Does Data Travel from Client to Server?

When a client sends a request to a server, the data is divided into smaller units called packets. These packets travel through networks using routing mechanisms and are reassembled at the destination.

## 7. How Does Data Travel from Server to Client?

The server processes the client's request and sends a response back through the network in packets. The client receives and reassembles the packets to display the requested information.

## 8. What is a Network Packet?

A network packet is a small unit of data transmitted across a network. It contains information such as source and destination addresses, protocol details, and the actual data payload.

## 9. What is a Public IP Address?

A public IP address is an address used to identify a network or device on the public internet. It is generally assigned by an Internet Service Provider (ISP) and can be reached over the internet, subject to network and firewall rules.

## 10. What is a Private IP Address?

A private IP address is used for communication between devices within a private network, such as a home or office network. It is not directly routable over the public internet and commonly uses NAT (Network Address Translation) to access external networks.

---

## Key Takeaways

- The Internet connects devices and networks around the world.
- IP addresses help identify network interfaces and route data.
- DNS translates domain names into IP addresses.
- Data travels across networks in smaller units called packets.
- Public IP addresses enable internet communication, while private IP addresses are used within local networks.
- TCP/IP provides the foundation for communication between devices.

## What I Learned Today

I understood how devices communicate over the internet, how DNS resolves domain names into IP addresses, and how data travels between clients and servers through network packets. I also learned the difference between public and private IP addresses.