# Lab 1 — Build a Net with BGP (Foster 202 Co. Network)

## Goals
* Configure the Foster 202 Co. Network only (ISPs and remote sites are Challenge 2).

* Configure interfaces and VLANs on the BTV Multi-Layer Switch.

* Set up OSPF routing between Burlington (BTV) and Montreal (MTL).

   * Verify successful pings between:

     * BTV-User Laptop (172.16.5.2)

       * BTV-DC Laptop (172.16.6.2)

         * MTL Laptop (172.16.20.2)

# Network Topology Overview

<html>
<body>
<!--StartFragment--><html><head></head><body>

Device | Interface | Connected To | Description
-- | -- | -- | --
BTV Multi-Layer Switch | Fa0/1 | BTV Router Fa0/0 | Trunk (VLAN 10 – Core)
  | Fa0/2 | BTV-User Laptop Fa0 | VLAN 5 – User Network
  | Fa0/6 | BTV-DC Laptop Fa0 | VLAN 6 – Data Center
BTV Router | Fa0/0 | BTV Switch Fa0/1 | 172.16.10.1/24
  | Se0/1/0 | MTL Router Se0/1/0 | 172.16.0.0/30
MTL Router | Fa0/0 | MTL 2950 Switch Fa0/1 | 172.16.20.1/24
  | Se0/1/0 | BTV Router Se0/1/0 | 172.16.0.2/30

</body></html><!--EndFragment-->
</body>
</html>

## Step 1: Configure VLANs on the BTV Multi-Layer Switch

vlan 5

 name users

vlan 6

 name dc

vlan 10

 name core

## Assign ports to VLANs

interface Fa0/2

 switchport access vlan 5

 switchport mode access

interface Fa0/6

 switchport access vlan 6

 switchport mode access

interface Fa0/1

 switchport access vlan 10

 switchport mode access

## Create VLAN interfaces (SVIs) with IPs

interface Vlan5

 ip address 172.16.5.1 255.255.255.0

 no shutdown

interface Vlan6

 ip address 172.16.6.1 255.255.255.0

 no shutdown

interface Vlan10

 ip address 172.16.10.2 255.255.255.0

 no shutdown

## Step 2: Enable IP Routing on the Switch

ip routing

## Step 3: Configure the BTV Router

interface FastEthernet0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown

interface Serial0/1/0

 ip address 172.16.0.1 255.255.255.252

 clock rate 64000

 no shutdown

## Step 4: Configure the MTL Router

interface FastEthernet0/0

 ip address 172.16.20.1 255.255.255.0

 no shutdown

interface Serial0/1/0

 ip address 172.16.0.2 255.255.255.252

 clock rate 64000

 no shutdown

## Step 5: Configure OSPF Routing

### On BTV Multi-Layer Switch

router ospf 1

 network 172.16.5.0 0.0.0.255 area 0

 network 172.16.6.0 0.0.0.255 area 0

 network 172.16.10.0 0.0.0.255 area 0

### On BTV Router

router ospf 1

 network 172.16.0.0 0.0.0.3 area 0

 network 172.16.10.0 0.0.0.255 area 0

### On MTL Router

router ospf 1

 network 172.16.0.0 0.0.0.3 area 0

 network 172.16.20.0 0.0.0.255 area 0

## Step 6: Verify Configuration

### Check interface status

show ip interface brief

* All VLAN and router interfaces should be up/up.

### Check OSPF neighbors

show ip ospf neighbor

* BTV switch and router should form adjacency.

### Check routing tables

* BTV Router

show ip route

* Should show:

O 172.16.20.0/24 via 172.16.0.2

* MTL Router

show ip route

* Should show:

O 172.16.10.0/24 via 172.16.0.1

## Step 7: Connectivity Testing

<html>
<body>
<!--StartFragment--><html><head></head><body>

Source | Destination | Expected Result
-- | -- | --
BTV-User Laptop (172.16.5.2) | BTV Gateway (172.16.5.1) | ✅ Success
BTV-DC Laptop (172.16.6.2) | BTV Gateway (172.16.6.1) | ✅ Success
BTV Switch | BTV Router (172.16.10.1) | ✅ Success
BTV-User Laptop | Montreal Laptop (172.16.20.2) | ✅ Success

</body></html><!--EndFragment-->
</body>
</html>

Sample successful ping:

C:\> ping 172.16.20.2

Reply from 172.16.20.2: bytes=32 time<1ms TTL=126

## Final Verification Screenshots
<img width="694" height="674" alt="Screenshot 2025-11-03 100927" src="https://github.com/user-attachments/assets/3dc524b2-bd1b-420b-8c04-ec6488ee258c" />

<img width="696" height="675" alt="Screenshot 2025-11-03 101002" src="https://github.com/user-attachments/assets/60408ea6-6b24-46a0-9c0a-e15a7951fd1d" />

<img width="685" height="639" alt="Screenshot 2025-11-03 100839" src="https://github.com/user-attachments/assets/0657e5bb-6f8f-4fcc-820c-a96993379773" />

# Summary

I Have:

Built a functional multi-site network using VLANs and OSPF.

Verified inter-VLAN and inter-site routing between BTV and MTL.

Completed the Foster 202 Co. internal network setup ready for Challenge 2.




