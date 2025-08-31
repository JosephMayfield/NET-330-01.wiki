## Tech Journal – Packet Tracer Review Lab
## Objective

The purpose of this lab was to review basic networking setup and configuration in Cisco Packet Tracer. Tasks included cabling devices, assigning IP addresses, verifying connectivity, analyzing traffic in simulation mode, and saving router configurations.

## Part 1: Network Setup and IP Configuration

Devices Placed on Workspace

Router

Two switches

One laptop (Foster)

One server (Skiff)

Connections

Straight-through cables were used to connect:

Laptop → Switch

Server → Switch

Switches → Router (FastEthernet interfaces)

Subnet Information

Foster subnet: 192.168.3.0/24

Skiff subnet: 192.168.1.0/24

Router Interface Configuration

Router FastEthernet0/0 → 192.168.3.1 /24 (Gateway for Foster)

Router FastEthernet0/1 → 192.168.1.1 /24 (Gateway for Skiff)

End Device Configuration

Foster Laptop:

IP Address: 192.168.3.2

Subnet Mask: 255.255.255.0

Default Gateway: 192.168.3.1

Skiff Server:

IP Address: 192.168.1.2

Subnet Mask: 255.255.255.0

Default Gateway: 192.168.1.1

Verification

A ping from the Foster laptop (192.168.3.2) to the Skiff server (192.168.1.2) was successful, confirming proper IP configuration and connectivity.

## Part 2: Traffic Analysis in Simulation Mode

Entered Simulation Mode in Packet Tracer.

On the laptop, opened the Web Browser and entered the IP address of the server (192.168.1.2).

Used Capture/Forward to observe packets as they traveled hop-by-hop across the network.

Observed the TCP 3-way Handshake (SYN, SYN-ACK, ACK) between the laptop and server.

Captured details of the HTTP Request packet showing source and destination addresses, TCP/HTTP encapsulation, and header information.

Part 3: Saving Router Configuration

Returned to Real-Time Mode.

From the Router → Config tab → saved the configuration to NVRAM.

Powered the router off (Physical tab → power button), then powered it back on.

Used the Fast Forward button to re-establish link connections.

Verified that router interfaces retained their IP configurations (192.168.3.1 and 192.168.1.1) after reboot, confirming the configuration was saved correctly.

## Conclusion

This lab reinforced key networking skills, including:

Correctly cabling devices with straight-through connections.

Assigning IP addresses and gateways to end devices and routers.

Verifying connectivity with pings.

Analyzing packet flow and the TCP/HTTP process in simulation mode.

Properly saving router configurations so settings persist after reboot.

Successful completion of the lab was confirmed by:

## Submit: screenshot of successful ping
<img width="523" height="171" alt="Screenshot 2025-08-31 192419" src="https://github.com/user-attachments/assets/dd1b2fd5-a674-4806-8396-279fe9309bd4" />

## SUBMIT: Screenshot of Details of a HTTP packet
<img width="765" height="165" alt="Screenshot 2025-08-31 193057" src="https://github.com/user-attachments/assets/8289b5ed-e1c8-40da-8349-1474620b64bb" />

