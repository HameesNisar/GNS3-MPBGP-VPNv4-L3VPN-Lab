# MP-BGP VPNv4 / MPLS L3VPN Lab (GNS3)

This project demonstrates a complete **VPNv4 MP-BGP (Multiprotocol BGP)** implementation across multiple Autonomous Systems using a simulated MPLS-style service provider topology in GNS3.  
The goal is to understand how **L3VPN routing**, **VRFs**, **MP-BGP**, **Route Reflectors**, and **PE/CE architecture** work together to transport isolated customer routes across a shared backbone.

---

## 📌 Topology Diagram

<img width="1861" height="895" alt="sssss" src="https://github.com/user-attachments/assets/1d042838-0c93-4853-b30c-ebff0e723cb0" />

---

## 📘 Overview

This lab uses multiple ASNs (101, 102, 103, 104, and 105) where routers are separated into:

- **Customer Edge (CE)**  
- **Provider Edge (PE)**  
- **Provider Core Routers (P)**  

Routing inside customer sites uses **IGP protocols**, while Provider Edge routers run **MP-BGP** with **VPNv4 address families** to carry customer routes across the multi-AS provider backbone.  
Route Reflectors are used to scale iBGP within the provider core.

---

## 🧩 Device Roles

### **Customer Edge Routers (CE)**
R1, R2, R3, R16, R17, R18, R19, R20, R21, R26, R27, R28, R33, R38, R39, R40

**Responsibilities:**
- Basic interface configuration  
- Run IGP (EIGRP in this topology)  
- Provide customer routes to PE routers  

---

### **Provider Edge Routers (PE)**
R4, R5, R8, R9, R10, R11, R12, R13, R14, R15, R22, R23, R24, R25, R34, R35, R36, R37

**Responsibilities:**
- Configure VRFs for customers  
- Assign customer-facing interfaces to the correct VRF  
- Run MP-BGP under address-family **vpnv4**  
- Run IGP internally (EIGRP)  
- Redistribute between IGP ↔ MP-BGP  
- Exchange VPNv4 routes with other PEs  

---

### **Provider Core Routers (P)**
R6, R7, R30, R31

**Responsibilities:**
- Internal provider connectivity  
- MP-BGP (address-family vpnv4)  
- Act as Route Reflectors for scalability  

---

## 🧩 Key Lab Concepts

### **1. VRF (Virtual Routing and Forwarding)**
Each customer network is isolated using VRFs. This ensures customers never see each other's prefixes despite using the same provider backbone.

---

### **2. MP-BGP (Multiprotocol BGP)**
PE and P routers use MP-BGP to carry:

- **VPNv4 routes** (IPv4 prefix + Route Distinguisher)  
- **Route Targets** for proper import/export  
- **Extended communities** for VRF association  

---

### **3. Route Reflectors**
Provider core routers (such as R6, R7, R30, R31) operate as Route Reflectors to avoid full-mesh iBGP inside the service provider AS.  
This ensures all PE routers receive VPNv4 routes without needing direct iBGP peering with every router.

---

### **4. Redistribution Between IGP and MP-BGP**
Since Customer Edge routers use IGP (EIGRP), Provider Edge routers must:

- Redistribute EIGRP → MP-BGP  
- Redistribute MP-BGP → EIGRP  

This allows customer routes to be carried across the SP backbone.

---

### **5. Loopback Interfaces**
Loopbacks (shown in blue) were configured on CEs and PEs for stable BGP peering and VPNv4 propagation.

---

### **6. Route Filtering (Distribute-List)**
The lab required two specific route filters:

- **Loopbacks from ASN 101 must not reach ASN 103**  
- **Loopbacks from ASN 102 must not reach ASN 105**

This was implemented via **distribute-lists**, preventing unwanted prefix propagation.

---

## 🏁 Conclusion

This project demonstrates a complete service-provider style **MP-BGP VPNv4 L3VPN** design, including:

- VRF-based customer isolation  
- Multi-AS MP-BGP architecture  
- Provider/Provider-Edge separation  
- Route Reflectors inside the backbone  
- VPNv4 route propagation  
- IGP redistribution  
- Controlled route filtering  
- Loopback-based BGP stability  

This lab is an excellent foundation for understanding **real MPLS L3VPN deployments** used by ISPs.

---
