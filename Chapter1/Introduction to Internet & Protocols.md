# Computer Networks – Introduction to Internet & Protocols (Chapter 1)

---

## 1. What Is the Internet? (1.1)

The Internet can be described in two ways:

1. Nuts-and-bolts view (hardware + software)
2. Services view (platform for applications)

---

## 2. Nuts-and-Bolts Description (1.1.1)

### Definition
- Internet = Global network connecting billions of devices
- Devices are called:
  👉 Hosts / End Systems

### Examples of End Systems
- PCs, laptops, mobiles
- Smart TVs, watches
- Cars, appliances
- IoT devices (thermostat, sensors)

---

### Communication Links

Devices are connected using:

| Medium | Example |
|--------|----------|
| Copper wire | Ethernet |
| Coaxial cable | Cable TV |
| Optical fiber | High-speed backbone |
| Radio waves | WiFi, Mobile |

- Speed measured in **bits per second (bps)**

---

### Packets

- Data is divided into small pieces
- Each piece = Packet
- Header added to each packet
- Packets are reassembled at destination

---

### Packet Switching

#### Packet Switch
- Device that forwards packets

#### Types

| Type | Usage |
|------|--------|
| Router | Network core |
| Switch | Access network |

---

### Path (Route)
- Sequence of links + switches
- Taken by a packet from source to destination

---

### Transportation Analogy

| Network | Transport |
|---------|-----------|
| Packet | Truck |
| Link | Road |
| Router | Junction |
| Host | Building |

---

### Internet Service Providers (ISPs)

#### Types
- Residential ISPs
- Corporate ISPs
- Mobile ISPs
- Public WiFi ISPs

---

### ISP Hierarchy

1. Lower-tier ISPs (local)
2. Upper-tier ISPs (global backbone)

Examples: AT&T, NTT, Level 3

---

### Protocols

#### Important Protocols
- TCP (Transmission Control Protocol)
- IP (Internet Protocol)

Together → TCP/IP

---

### Standards

#### IETF
- Internet Engineering Task Force
- Develops standards

#### RFCs
- Request for Comments
- Technical documents

#### IEEE
- Ethernet
- WiFi standards (802.x)

---

## 3. Services Description (1.1.2)

---

### Internet as a Service Platform

Internet provides services to:

- Email
- Web
- Streaming
- Gaming
- Social media
- Cloud apps

These are called:
👉 Distributed Applications

---

### Distributed Applications

- Run on multiple end systems
- Exchange data over network
- Do NOT run on routers

---

### Application Development

Steps:
1. Write programs (Java, C, Python)
2. Run on end systems
3. Communicate via Internet

---

### Socket Interface

#### Definition
- Interface between application and Internet

- Helps programs:
  👉 Send/receive data

---

### Postal Analogy

| Postal System | Internet |
|--------------|----------|
| Letter | Data |
| Envelope | Packet |
| Address | IP Address |
| Postbox | Socket |

---

### Internet Services

Provides:
- Reliable service
- Fast delivery
- Best-effort delivery
- Real-time service

(Explained in later chapters)

---

## 4. What Is a Protocol? (1.1.3)

---

### Definition

A protocol is:

> A set of rules for communication

---

### Human Protocol Example

Example: Asking time

Steps:
1. Say "Hi"
2. Get reply
3. Ask time
4. Get answer

Follows fixed rules

---

### Classroom Example

- Teacher asks
- Student raises hand
- Teacher allows
- Student asks
- Teacher replies

= Protocol

---

### Network Protocol

Used by:
- Computers
- Routers
- Phones
- Servers

Controls:
- Data sending
- Data receiving
- Speed
- Path
- Errors

---

### Examples

| Protocol | Purpose |
|----------|---------|
| TCP | Reliable data |
| IP | Addressing |
| HTTP | Web |
| SMTP | Email |
| FTP | File transfer |

---

### Web Example (HTTP)

Steps:
1. Browser sends request
2. Server replies
3. Browser sends GET
4. Server sends page

---

### Formal Definition

A protocol defines:

1. Message format
2. Message order
3. Actions on sending
4. Actions on receiving

---

## 5. Importance of Protocols

- Enable communication
- Ensure compatibility
- Avoid confusion
- Make Internet work

Without protocols → No networking

---

## 6. Summary (Exam Ready)

---

### Internet
- Global network of hosts
- Connected by links and routers
- Uses TCP/IP

---

### Two Views
1. Hardware view
2. Service view

---

### Packets
- Small data units
- Travel via routers

---

### ISPs
- Provide Internet access
- Interconnected globally

---

### Socket
- Interface for apps

---

### Protocol
- Rules for communication
- Defines message + action

---

### Key Line (Very Important)

> A protocol defines the format and order of messages and actions taken.

---


