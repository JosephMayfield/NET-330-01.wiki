# Alternative - Lab 4-1 Small Enterprise Lab

## Hospital Network Design — Main Campus

### Overview

This project implements the main campus network of a hospital, consisting of three buildings:

* West Building

* Central Building (Data Center)

* East Building

Each building includes:

* One Multilayer Switch (MLS) acting as the distribution router

* Two Wing Switches (Clinic and Admin)

* Two end-user PCs

Routing is performed using Switched Virtual Interfaces (SVIs) on the MLS devices with the `ip routing` command enabled.

<html>
<body>

## Subnet Table
<!--StartFragment--><html><head></head><body>
VLAN | Department | Subnet | Gateway IP
-- | -- | -- | --
100 | West Clinic | 192.168.10.0/24 | 192.168.10.1
110 | West Admin | 192.168.11.0/24 | 192.168.11.1
200 | Central Clinic | 192.168.20.0/24 | 192.168.20.1
210 | Central Admin | 192.168.21.0/24 | 192.168.21.1
300 | East Clinic | 192.168.30.0/24 | 192.168.30.1
310 | East Admin | 192.168.31.0/24 | 192.168.31.1

</body></html><!--EndFragment-->
</body>
</html>

## End Device IP Assignments
<html>
<body>

<!--StartFragment--><html><head></head><body>
PC | Building | VLAN | IP Address | Subnet Mask | Default Gateway
-- | -- | -- | -- | -- | --
West Clinic PC | West | 100 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1
West Admin PC | West | 110 | 192.168.11.10 | 255.255.255.0 | 192.168.11.1
Central Clinic PC | Central | 200 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1
Central Admin PC | Central | 210 | 192.168.21.10 | 255.255.255.0 | 192.168.21.1
East Clinic PC | East | 300 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1
East Admin PC | East | 310 | 192.168.31.10 | 255.255.255.0 | 192.168.31.1

</body></html><!--EndFragment-->
</body>
</html>

## VLAN Summary

<html>
<body>

<!--StartFragment--><html><head></head><body>
Building | VLANs Used | Purpose
-- | -- | --
West | 100, 110 | Clinic and Admin
Central | 200, 210 | Clinic and Admin
East | 300, 310 | Clinic and Admin

</body></html><!--EndFragment-->
</body>
</html>

#### Wing Switches:

* Fa0/2 = PC access port

* Gi0/1 = uplink trunk to MLS

#### MLS Devices:

* Gi1/0/1 = Clinic Wing uplink

* Gi1/0/2 = Admin Wing uplink

## MLS SVI Configuration Summary

### West MLS

`interface vlan 100`

 `ip address 192.168.10.1 255.255.255.0`

 `no shutdown`

`interface vlan 110`

 `ip address 192.168.11.1 255.255.255.0`

 `no shutdown`

`ip routing`

### Central MLS

`interface vlan 200`

 `ip address 192.168.20.1 255.255.255.0`

 `no shutdown`

`interface vlan 210`

 `ip address 192.168.21.1 255.255.255.0`

 `no shutdown`

`ip routing`

### East MLS

`interface vlan 300`

 `ip address 192.168.30.1 255.255.255.0`

 `no shutdown`

`interface vlan 310`

 `ip address 192.168.31.1 255.255.255.0`

 `no shutdown`

`ip routing`

## Trunk Configuration Summary

General trunk configuration template used across MLS and Wing Switch uplinks:

`interface gigabitEthernetX/X/X`

 `switchport mode trunk`

 `switchport trunk allowed vlan <building VLANs>`

 `no shutdown`

## Cabling Standards

* MLS to Wing Switches: Copper Straight-Through cables

* Wing Switches to PCs: Copper Cross-Over cables

Trunk interfaces validated using:

`show interfaces trunk`

## Connectivity Testing Results

### Intra-VLAN Testing

Each PC successfully pinged its default gateway.

## Inter-VLAN Testing (within buildings)

Clinic and Admin PCs in the same building communicated successfully via the MLS.

### Cross-Building Routing Tests

Pings between buildings were successful:

* West to Central

* Central to East

* East to West

* Admin to Clinic networks across buildings

This verifies correct Layer 3 routing and VLAN trunk propagation across the campus.

# Status

The main campus hospital network is fully built and operational.
All VLANs, trunks, SVIs, PCs, and routing configurations have been validated.
This documentation reflects the complete configuration required for the assignment.

# Deliverables

This section outlines the required deliverables for the Main Campus Hospital Network Project. Screenshots and exported Packet Tracer files must be submitted as part of the final documentation.

### 1. Packet Tracer Topology File

Deliverable:
Upload your completed .pkt file showing the fully configured West, Central, and East buildings. 

### 2. Device Configuration Screenshots

Deliverable:
Provide screenshots of the running configurations for:

All three MLS devices

<img width="384" height="1606" alt="image" src="https://github.com/user-attachments/assets/c0022dca-fd3c-4f81-b266-96f7a9a7eed1" />

<img width="318" height="1629" alt="image" src="https://github.com/user-attachments/assets/d6e44f10-0358-42b5-b890-95e34f4bf4ef" />

<img width="351" height="1622" alt="image" src="https://github.com/user-attachments/assets/3ffffc64-9371-434d-8466-ce9439d27896" />

All six Wing Switches

<img width="373" height="1457" alt="image" src="https://github.com/user-attachments/assets/6eed2e8f-b67d-47a9-89c2-1bab41f5d68f" />

<img width="350" height="1555" alt="image" src="https://github.com/user-attachments/assets/a8d88b81-323a-490e-b419-069a40022f0f" />

<img width="357" height="1457" alt="image" src="https://github.com/user-attachments/assets/bd78c22b-d939-45e4-a159-cfca612fde81" />

<img width="432" height="1598" alt="image" src="https://github.com/user-attachments/assets/a546c3c4-e8bc-40df-afdf-1239859e9527" />

<img width="401" height="1557" alt="image" src="https://github.com/user-attachments/assets/6aec9524-a89c-4c82-a998-dbcb228898f7" />

<img width="300" height="1408" alt="image" src="https://github.com/user-attachments/assets/e3b99cb2-7ca8-4f46-8645-ca9dddfabcc7" />

### 3. VLAN and Trunk Verification

Deliverable:
Provide screenshots confirming:

<img width="673" height="489" alt="image" src="https://github.com/user-attachments/assets/ba6c4f3d-cff6-4c4d-8213-bea2419a668c" />

<img width="700" height="495" alt="image" src="https://github.com/user-attachments/assets/e5e24ad6-969b-4b61-bc7a-31b738ddeafa" />

<img width="758" height="492" alt="image" src="https://github.com/user-attachments/assets/65f8d736-3ac5-4f24-9b83-a95ecdd5cee9" />

<img width="650" height="425" alt="image" src="https://github.com/user-attachments/assets/95e0a9bb-48c6-46e3-978d-3c649f34cda2" />

<img width="655" height="406" alt="image" src="https://github.com/user-attachments/assets/62afde50-c7ce-4e70-bb3f-724d0d7ea402" />

<img width="652" height="405" alt="image" src="https://github.com/user-attachments/assets/8f5697dd-c77e-48d0-a2c6-bf7a59859480" />

<img width="652" height="407" alt="image" src="https://github.com/user-attachments/assets/ead9d0b6-592a-41a4-bb34-0abb264b4034" />

<img width="654" height="407" alt="image" src="https://github.com/user-attachments/assets/21109c0a-7815-46f3-8c79-471bf8ea5782" />

<img width="653" height="406" alt="image" src="https://github.com/user-attachments/assets/c705a114-f592-4bc3-8bb7-1693a8589a72" />

VLANs appear correctly in `show vlan brief`

Trunk links appear correctly in `show interfaces trunk`

### 4. End Device Connectivity Tests

Deliverable:
Screenshots showing successful pings:

A. Each PC → Its Gateway

<img width="697" height="671" alt="image" src="https://github.com/user-attachments/assets/c7127363-d167-4c98-9672-99a383919b2c" />

<img width="698" height="678" alt="image" src="https://github.com/user-attachments/assets/9755f87c-c06e-494c-9783-2ba99695fcbf" />

<img width="696" height="679" alt="image" src="https://github.com/user-attachments/assets/e1d4adf3-e018-4be6-80c6-434f8aaaaba0" />

<img width="700" height="677" alt="image" src="https://github.com/user-attachments/assets/e74321eb-3663-4a0a-910f-2b1fb6614202" />

<img width="696" height="676" alt="image" src="https://github.com/user-attachments/assets/817c66eb-e56b-44bc-a7df-15bd6e681fd3" />

<img width="694" height="674" alt="image" src="https://github.com/user-attachments/assets/f08666ec-c9a7-48db-bee4-7cff8bf21406" />


B. Clinic PC → Admin PC (same building)

* West Building

<img width="634" height="217" alt="image" src="https://github.com/user-attachments/assets/866c59d5-fc33-4080-a7d0-074d04b3aa5d" />

* Central Building

<img width="633" height="215" alt="image" src="https://github.com/user-attachments/assets/dfc4dd2a-f8ef-45c8-b1ed-cc744acf7f41" />

* East Building

<img width="634" height="215" alt="image" src="https://github.com/user-attachments/assets/29180b27-58d6-4f46-8de5-4adad6e20031" />

C. Deliverable - Clinic PC on North can ping Admin PC on South

<img width="696" height="675" alt="image" src="https://github.com/user-attachments/assets/524fbf28-ec5f-4539-a8d1-4f7327ded985" />



# Written Summary of Network Design

The design of the Main Campus Hospital network consisted of three buildings named East, Central, and West, each with two VLANs: Clinic and Admin. Each of the buildings has a Multi-Layer Switch to facilitate inter-VLAN routing and are connected to a Core Switch through the MLS switches.

VLANs were established for each building (100 through 310) and assigned to access interfaces for the computers. Trunk interfaces employing 802.1Q protocols were established among the switches, and all VLANs were added to the allowed list to enable the flow of packets across buildings. SVIs (gateway interfaces) were established in each MLS, and ip routing was enabled to facilitate routing across all VLANs.

The PCs were assigned IP addresses in the VLAN subnets in their respective buildings, and network connectivity was verified by ping tests. Successful ping tests across the buildings, for instance, East Clinic PC to Central Admin PC, verified that the VLANs, trunks, and routing worked properly.

Troubleshooting involved resolving problems concerning the absent VLANs in the trunk ports and the incorrect assignment of access ports and routing in MLS equipment. The network worked properly after the changes and allowed communications between all the buildings and VLANs.

## packet Tracer File Photo

<img width="1679" height="988" alt="image" src="https://github.com/user-attachments/assets/3506dbca-6e17-4fcc-9da3-fdb7397e5952" />



