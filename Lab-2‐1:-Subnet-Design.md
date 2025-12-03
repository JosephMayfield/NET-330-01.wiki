## Tech Journal Entry – VLAN, Trunking, and Router-on-a-Stick Lab
### 1. Navigating User, Privileged, and Global Configuration Modes

In this lab, I practiced moving between the major IOS command modes on Cisco switches and routers. When a device first loads, it starts in User EXEC mode, which is indicated by the > prompt. This mode is limited and mostly used for basic commands like viewing information. To enter more advanced commands, I typed enable to move into Privileged EXEC mode, shown by the # prompt. This mode allows access to system-wide commands such as show running-config and show vlan.

### Below is the final addressing table used in the lab:

<html>
<body>
<!--StartFragment--><html><head></head><body>

VLAN | Name | Hosts Needed | Network | Mask | Gateway (SVI)
-- | -- | -- | -- | -- | --
1 | Management | 250 | 10.26.10.0 | 255.255.255.0 | 10.26.10.1
100 | Faculty/Staff | 200 | 10.26.11.0 | 255.255.255.0 | 10.26.11.1
110 | Student | 450 | 10.26.8.0/23 | 255.255.254.0 | 10.26.8.1
130 | Lab 1 (StuLab1) | 35 | 10.26.12.0/26 | 255.255.255.192 | 10.26.12.1
140 | Lab 2 (StuLab2) | 35 | 10.26.12.64/26 | 255.255.255.192 | 10.26.12.65
200 | StuWireless | 900 | 10.26.0.0/22 | 255.255.252.0 | 10.26.0.1
210 | FSWireless | 650 | 10.26.4.0/22 | 255.255 |  

</body></html><!--EndFragment-->
</body>
</html>

To configure the device, I entered Global Configuration mode by typing configure terminal. The prompt changes to (config)#, meaning the device is ready for configuration changes such as creating VLANs or enabling routing. When working with specific interfaces, I used interface Fa0/x or interface range Fa0/x - y, which moved me into Interface Configuration mode, shown by (config-if)#. Understanding these modes was important because certain commands only work in the correct configuration level.

### 2. Creating VLANs

A major part of the lab involved creating VLANs for different groups of users. I used the following commands to create each VLAN:

`vlan 100`

 `name FacStaff`

`vlan 110`

 `name Student`

`vlan 130`

 `name StuLab1`

`vlan 140`

 `name StuLab2`

Creating VLANs allows a network to be segmented logically so that devices are grouped by function or department, even if they are physically connected to different switches. Each VLAN acted like its own separate network, and later I enabled routing between them on the core switch.

### 3. Setting Switchports to Access Mode

After creating VLANs, I assigned switchports to the correct VLANs using interface ranges. Access mode ensures a port carries traffic for only one VLAN. The command sequence was:

`interface range Fa0/4 - 12`

 `switchport mode access`

 `switchport access vlan 100`

### 4. Setting Trunk Ports

Between switches, I configured trunk ports so multiple VLANs could travel over a single connection. Since the Cisco 2960 switches in Packet Tracer do not require (or support) a trunk encapsulation command, I used:

`interface Fa0/1`

 `switchport mode trunk`

 `switchport trunk allowed vlan all`


Trunks were essential for allowing VLAN traffic from the edge switches to reach the core switches, where inter-VLAN routing happened. Without the trunking configuration, only the native VLAN would pass traffic and routing would fail.

### 5. Using Interface Ranges

I learned that the interface range command saves a huge amount of time and prevents configuration mistakes. Instead of configuring each port manually, I could select a group of ports that needed the same settings. For example, to assign all student ports:

`interface range Fa0/13 - 20`

 `switchport mode access`

 `switchport access vlan 110`


Using interface ranges made the setup more consistent and reduced the chance of missing a port or assigning it to the wrong VLAN.

### 6. Routing Between VLANs (Router-on-a-Stick / SVI Routing)

On the core switch, I enabled Layer 3 routing with the command:

`ip routing`


Then I created SVIs (Switched Virtual Interfaces) for each VLAN:

`interface vlan 100`

 `ip address 10.26.11.1 255.255.255.0`

 `no shutdown`


These SVI addresses acted as the default gateways for all devices inside each VLAN. Once all SVIs were configured, devices in different VLANs were able to ping each other through the core switch.

### 7. What I Learned / Final Reflection

This lab helped me understand how real enterprise networks segment traffic using VLANs and how trunk links carry multiple VLANs across switches. I practiced configuring access ports, trunk ports, VLAN creation, SVIs, and routing between VLANs. I also learned the importance of accurate port assignments—one wrong port in the wrong VLAN can break end-to-end connectivity. By the end of the lab, all pings succeeded across buildings and VLANs, proving that the switching and routing configurations were correct.

<img width="1427" height="854" alt="image" src="https://github.com/user-attachments/assets/d6be2a84-dcbe-4c22-a6a5-153224a67fa6" />




