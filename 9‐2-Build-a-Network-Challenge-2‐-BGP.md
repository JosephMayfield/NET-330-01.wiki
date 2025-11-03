# Lab 9-2: Network Challenge 2 – BGP

## Objective
Extend the existing Foster 202 Co network (from Challenge 1) by configuring BGP (Border Gateway Protocol) to connect to a Partner Network and a Customer Network through two ISPs.

## Topology Overview

<html>
<body>

<!--StartFragment--><html><head></head><body>
Connection | Cable Type | Interfaces
-- | -- | --
BTV Router → Vermont ISP | Copper crossover | Fa0/1 ↔ Fa0/1
Vermont ISP → Pacific ISP | Copper crossover | Fa0/0 ↔ Fa0/0
Pacific ISP → Partner Co Router | Copper crossover | Fa0/1 ↔ Fa0/0
Partner Co Router → Partner Switch | Straight-through | Fa0/1 ↔ Fa0/1
Partner Switch → Partner PC | Straight-through | Fa0/2 ↔ Fa0
Pacific ISP → Customer Co Router | Serial DCE/DTE | S0/1/0 ↔ S0/1/0
Customer Co Router → Customer Switch | Straight-through | Fa0/0 ↔ Fa0/1
Customer Switch → Customer PC | Straight-through | Fa0/2 ↔ Fa0
BTV Router → MTL Router | Serial DCE/DTE | Existing from Challenge 1

</body></html><!--EndFragment-->
</body>
</html>

# Configuration Steps

## Step 1 – Set Up BTV Router Default Route

On the BTV Router, configure a default route pointing toward the ISP and advertise it via OSPF.

configure terminal

ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1

 default-information originate

end

write

## Step 2 – Configure BGP for Each Autonomous System

### AS 1010 – Vermont ISP

router bgp 1010

 bgp log-neighbor-changes

 neighbor 192.168.2.2 remote-as 202

 neighbor 192.168.3.1 remote-as 2054

 network 192.168.1.0 mask 255.255.255.252

 network 192.168.2.0 mask 255.255.255.252

### AS 2054 – Pacific ISP

router bgp 2054
 bgp log-neighbor-changes

 neighbor 192.168.3.2 remote-as 1010

 neighbor 192.168.4.2 remote-as 5132

 network 192.168.3.0 mask 255.255.255.252

 network 192.168.4.0 mask 255.255.255.252

### AS 5132 – Customer Co

router bgp 5132

 bgp log-neighbor-changes

 neighbor 192.168.4.1 remote-as 2054

 network 10.10.2.0 mask 255.255.255.0

## Step 3 – Verify Serial Links

### Ensure the serial interface between Pacific ISP and Customer Co is up/up.

show ip interface brief

### If one side is DCE, set the clock rate:

interface Serial0/1/0

 clock rate 64000

 no shutdown

## Step 4 – Verify BGP Neighbor Relationships

### On each router:

show ip bgp summary

### ✅ Expected Result:
Each neighbor should show State = Established and exchange prefixes.

## Step 5 – Verify Routing Tables

show ip route

Confirm that:

* Pacific ISP sees Customer’s 10.10.2.0/24

* Vermont ISP sees Foster 202 Co internal routes (via BTV)

* Customer Co sees external routes learned from BGP

Step 6 – Final Connectivity Test

From the Customer PC, ping the Data Center Station.

ping 172.16.5.10

Reply from 172.16.5.10: bytes=32 time<1ms TTL=128

# Reflection:
This lab demonstrated how BGP is used to connect multiple autonomous systems, allowing internal OSPF networks to advertise external reachability through default-information originate and redistribution.
The configuration emphasized:

* Default route propagation from BTV to the rest of Foster 202 Co

* Controlled prefix advertisement between ISPs and customer networks

* Use of BGP neighbor statements and AS relationships

* Verifying routes and ensuring peering stability

<img width="699" height="676" alt="Screenshot 2025-11-03 151842" src="https://github.com/user-attachments/assets/220275c0-2bcc-455c-9322-69d8453cf938" />

<img width="697" height="674" alt="Screenshot 2025-11-03 151903" src="https://github.com/user-attachments/assets/08c7a5c6-94e1-45b4-8ff9-86480dd245cf" />

<img width="698" height="674" alt="Screenshot 2025-11-03 151930" src="https://github.com/user-attachments/assets/4de17467-49fc-4719-ba9e-5f347b4d0362" />

<img width="1536" height="1024" alt="ping screenshot" src="https://github.com/user-attachments/assets/0565ff35-fa03-468d-8fe6-3099e1a46452" />






