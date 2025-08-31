# Lab 1-1: Simple Network Hardware lab

## Objective  
The purpose of this lab was to physically build a small network using real Cisco and networking equipment. We practiced making Ethernet connections, consoling into a Cisco router, assigning subnets, configuring IP addresses, and verifying connectivity between devices.  

---

## Equipment Used  
- Cisco **1841 Router**  
- **Netgear Switches** (substitute for Cisco 2960)  
- **Foster Workstations** booted to **Kali Linux (USB live environment)**  
- USB-to-Serial **Console Cable** (light blue)  
- Standard **Ethernet cables**  

---

## Steps Completed  

### 1. Physical Connections  
- Connected the laptops/servers to switches using Ethernet cables.  
- Connected switches to the Cisco 1841 router using **FastEthernet ports** (not Serial).  
- Used a USB console cable to connect a Foster workstation to the router console port.  

---

### 2. Console Access  
- Checked the COM port in **Device Manager** on the workstation.  
- Opened **PuTTY** → Connection type: **Serial**.  
- Configured serial settings:  

Serial Line: COM# (from Device Manager)
Speed (bits/sec): 9600
Data bits: 8
Parity: None
Stop bits: 1
Flow Control: None

- Opened the session, hit **Enter**, and successfully accessed the router console.  

---

### 3. Network Configuration  
- Assigned subnets:  
  - Foster subnet: `192.168.3.0/24`  
  - Skiff subnet: `192.168.1.0/24`  
- Configured router FastEthernet interfaces with appropriate IPs.  
- Configured IPs on both the laptop and server running Kali Linux.  

---

### 4. Connectivity Test  
- From the laptop, **pinged the server** successfully.  
- Screenshot of successful ping recorded as lab proof.  

---

### 5. Router Configuration Persistence  
- Saved router configuration to **NVRAM**.  
- Powered off and restarted the router.  
- Verified that the IP configurations remained after reboot.  

---

### 6. Booting to Kali Linux  
- Inserted USB Kali thumbdrive into the workstation.  
- Pressed **F10** at NUC splash screen → selected **UEFI Vendor Boot option**.  
- Chose **Live System (amd64)** to load into Kali desktop.  
- Default credentials (if needed):  

Username: kali
Password: kali

---

## Key Takeaways  
- Practiced **console access** and router setup using PuTTY.  
- Learned to physically cable and configure a small network with subnets.  
- Successfully tested connectivity using **ping**.  
- Practiced saving configurations to persist across router reboots.  
- Booted machines into **Kali Linux live environments** for endpoint setup.  

---

## Evidence  
- ![1000009677](https://github.com/user-attachments/assets/974a8700-3020-4b5b-9980-e0720cf7e3c4)
