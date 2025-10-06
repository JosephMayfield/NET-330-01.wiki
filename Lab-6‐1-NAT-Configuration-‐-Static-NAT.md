# Class Activity 1 – Configuring Static NAT

## Overview
In this lab, I configured **Static Network Address Translation (NAT)** to allow an internal web server to be accessed from an external network using a public IP address. The private web server was assigned the IP **10.0.0.2**, and the goal was to map it to the public IP **50.0.0.1**. This configuration simulates how real-world networks expose internal resources (like web servers) to the internet while maintaining internal network security and structure.

The activity involved two routers:
- **Router 1 (R1)** – Connected to the internal LAN and the web server.
- **Router 0 (R0)** – Connected to an external network (30.0.0.0/8).
The routers were connected via a serial interface using the 20.0.0.0/8 network.

---

## Objective
The purpose of this lab was to:
1. Configure router interfaces and establish communication between two networks.
2. Implement static routing to allow packets to reach both routers.
3. Configure **Static NAT** on Router 1 to map the web server’s internal IP to a public IP.
4. Verify connectivity and ensure that an external host could access the internal web page using the public address (50.0.0.1).

---

## Step 1: Configure Router Interfaces

### Router 1 (R1)
R1 connects to the internal network and to R0 through a serial interface.

Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 10.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 20.0.0.2 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit

Router>enable
Router#configure terminal
Router(config)#hostname R0
R0(config)#interface fastethernet 0/0
R0(config-if)#ip address 30.0.0.1 255.0.0.0
R0(config-if)#no shutdown
R0(config-if)#exit
R0(config)#interface serial 0/0/0
R0(config-if)#ip address 20.0.0.1 255.0.0.0
R0(config-if)#clock rate 64000
R0(config-if)#bandwidth 64
R0(config-if)#no shutdown
R0(config-if)#exit

R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1

R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2

Step 3: Verify Connectivity Before NAT

At this point, internal and external devices could only reach their respective routers (for example, PCs could ping 20.0.0.1 or 30.0.0.1), but the web server (10.0.0.2) was still unreachable from the external network. This demonstrated the need for NAT to bridge communication between private and public networks.

Step 4: Configure Static NAT on R1
Define Inside and Outside Interfaces

The interfaces were designated for NAT translation

R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit

R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit

R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1

Step 5: Testing and Verification

Once the configuration was complete, the external PC was able to ping 50.0.0.1 successfully, confirming the NAT translation was functioning.
Finally, when the user opened a browser and entered http://50.0.0.1/
, the web server’s homepage loaded successfully, proving the static NAT configuration worked as intended.

Results and Takeaways

The internal server at 10.0.0.2 became accessible from the external network as 50.0.0.1.

Static NAT provided a permanent one-to-one mapping, ensuring that the server’s public IP remained constant.

This technique is ideal for devices that must always be reachable from external networks, such as web servers or mail servers.

The lab demonstrated how NAT acts as a bridge between private IP addressing schemes and public Internet communication, maintaining both accessibility and network security.

Reflection

This lab deepened my understanding of Static NAT and its role in network communication. I learned how to properly configure inside and outside interfaces, apply static mappings, and verify connectivity. The hands-on approach helped reinforce the theory behind NAT and its practical use in real-world networking environments, particularly how organizations make internal 
resources available externally while preserving internal network privacy.

## Submit Screenshot of the PC successfully viewing the page at 50.0.0.1

<img width="570" height="294" alt="Screenshot 2025-10-06 102518" src="https://github.com/user-attachments/assets/a8cd6107-c562-4f14-b8ab-014c0b356e63" />


