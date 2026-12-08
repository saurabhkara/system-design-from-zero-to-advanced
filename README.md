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

# Day 03 – Back-of-the-Envelope Estimation 📊

## 1. What is Back-of-the-Envelope Estimation?

Back-of-the-Envelope Estimation is a technique used to calculate approximate system requirements using simple mathematical calculations and assumptions. It helps engineers estimate storage, bandwidth, throughput, latency, and infrastructure requirements without performing complex calculations.

## 2. Why Do We Need Estimation?

Before designing a system, engineers need to understand the expected workload and infrastructure requirements. Estimation helps make informed architectural decisions, identify potential bottlenecks, and choose appropriate technologies.

## 3. Requirement Gathering for Estimation

Before estimating a system, engineers gather important requirements such as the number of users, daily active users (DAU), requests per user, read/write operations, average request size, and expected traffic growth.

These requirements help estimate the resources needed to build and operate the system.

## 4. Important Metrics in System Estimation

### A. Latency
Latency is the time taken to complete an operation or respond to a request. It helps engineers understand how quickly a system responds to user actions.

### B. Throughput
Throughput measures the amount of work a system can process within a given time. It is commonly measured in requests per second (RPS) or queries per second (QPS).

### C. Bandwidth
Bandwidth refers to the maximum amount of data that can be transferred over a network within a given time. It is commonly measured in bits per second (bps).

### D. Read-Heavy vs Write-Heavy Systems
A read-heavy system performs significantly more read operations than write operations, whereas a write-heavy system receives more write operations. Understanding this workload helps engineers choose suitable databases, caching strategies, and architectures.

## 5. Percentiles in System Design

Percentiles help measure how system performance is experienced across different requests.

### P50 (50th Percentile)
50% of requests complete within this time. It represents the median response time.

### P95 (95th Percentile)
95% of requests complete within this time, while the remaining 5% take longer. Companies use P95 to understand the experience of most users, including slower requests.

### P99 (99th Percentile)
99% of requests complete within this time, while the remaining 1% take longer. It helps identify unusually slow requests and performance bottlenecks.

## 6. General Hardware Latency

Understanding approximate hardware operation times helps engineers estimate system performance and identify bottlenecks.

| Operation | Approximate Latency |
|---|---:|
| CPU register access | ~0.3 ns |
| CPU L1 cache access | ~1 ns |
| CPU L2 cache access | ~4 ns |
| CPU L3 cache access | ~10 ns |
| RAM read | ~100 ns |
| SSD random read | ~100 µs |
| HDD disk seek | ~10 ms |
| Network round trip (same data center) | ~0.5 ms |

*Note: These are illustrative approximations. Actual latency depends on hardware, workload, network distance, and other conditions.*

## 7. Internet Speed and the Speed of Light

Data travels through physical transmission media using electrical signals, radio waves, or light. Although light travels at approximately 300,000 km/s in a vacuum, it travels slower through fiber-optic cables.

Network latency depends on physical distance, transmission medium, routing, and processing delays.

## 8. Understanding Data Measurement Units

Understanding data units is essential for calculating storage and bandwidth requirements.

| Unit | Approximate Conversion |
|---|---|
| 1 Byte (B) | 8 bits |
| 1 KB | 1,000 Bytes |
| 1 MB | 1,000 KB |
| 1 GB | 1,000 MB |
| 1 TB | 1,000 GB |

**Binary approximation:**

- 1 KiB = 1,024 Bytes
- 1 MiB = 1,024 KiB
- 1 GiB = 1,024 MiB
- 1 TiB = 1,024 GiB

## 9. Why Do We Use Approximation?

During system design interviews, engineers use rounded numbers and simplified calculations to estimate system requirements quickly. The objective is to understand the scale of the problem rather than achieve mathematically perfect results.

Approximation saves time and helps engineers focus on architectural decisions and trade-offs.

## Key Takeaways

- Back-of-the-Envelope Estimation helps calculate approximate system requirements.
- Requirement gathering is the first step before performing estimations.
- Latency, throughput, and bandwidth are important system performance metrics.
- Read-heavy and write-heavy workloads influence architectural decisions.
- P95 and P99 help understand the performance experienced by users.
- Hardware latency and data measurement units help perform realistic calculations.
- Approximation makes system design discussions faster and more practical.

## What I Learned Today

I learned how engineers estimate system requirements before designing an architecture. I understood how to calculate approximate latency, throughput, bandwidth, and storage requirements, identify read-heavy and write-heavy systems, and use percentiles to measure system performance.