* **Student:** Joseph Mayfield
* **Date:** October 8, 2025
* **Lab Title:** Configuring Port Address Translation (PAT)
* **Device Used:** Cisco IOS Routers (Router1 = NAT device, Router2 = Gateway)

# Objective

The goal of this lab was to configure Port Address Translation (PAT) on Router1 so that multiple internal devices using private IP addresses (192.168.0.0/24) could access an external network using one public IP address (30.0.0.120).

PAT (also known as NAT Overload) allows many internal hosts to share a single external IP by tracking sessions using unique TCP/UDP port numbers.

# Network Topology

This lab uses a two-router setup to simulate a private internal network connecting to an external public network through Network Address Translation (NAT) and Port Address Translation (PAT).

Router1 functions as the NAT gateway, translating private IP addresses from the internal LAN into a single public IP address for internet access.

Router2 serves as the external gateway, representing the internet or a service provider network.

The internal LAN consists of multiple client PCs that use private addresses in the 192.168.0.0/24 range.

The external network includes a web server (20.0.0.2) that internal users access through PAT.

# Configuration Steps

## Step 1: Configure Router1 Interfaces

* `R1(config)# interface FastEthernet0/0`
* `R1(config-if)# ip address 192.168.0.1 255.255.255.0`
* `R1(config-if)# no shutdown`
* `R1(config-if)# ip nat inside`
* `R1(config-if)# exit`

* `R1(config)# interface Serial0/0/0`
* `R1(config-if)# ip address 30.0.0.1 255.0.0.0`
* `R1(config-if)# no shutdown`
* `R1(config-if)# ip nat outside`
* `R1(config-if)# exit`

## Explanation:

The inside interface connects to the private LAN.

The outside interface connects to the public network.

The ip nat inside/outside commands define the traffic direction for NAT.

# Step 2: Configure Router2 Interfaces and Routing

* `R2(config)# interface FastEthernet0/0`
* `R2(config-if)# ip address 20.0.0.1 255.0.0.0`
* `R2(config-if)# no shutdown`
* `R2(config-if)# exit`

* `R2(config)# interface Serial0/0/0`
* `R2(config-if)# ip address 30.0.0.2 255.0.0.0`
* `R2(config-if)# no shutdown`
* `R2(config-if)# exit`

* `R2(config)# ip route 192.168.0.0 255.255.255.0 30.0.0.1`

## Explanation:

Router2 provides the external gateway and needs a static route back to the internal network.

# Step 3: Configure Default Route on Router1

`R1(config)# ip route 0.0.0.0 0.0.0.0 30.0.0.2`

## Explanation:

This sets Router2 as the default next-hop for all non-local traffic.

# Step 4: Configure PAT on Router1

* `R1(config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`
* `R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255`
* `R1(config)# ip nat inside source list 1 pool test overload`

## Explanation:

* `ip nat pool test`: Creates a pool using the public IP (30.0.0.120).

* `access-list 1 permit 192.168.0.0 0.0.0.255`: Defines which internal IPs can use NAT.

* `ip nat inside source list 1 pool test overload`: Enables PAT — multiple internal clients share one public IP using unique port numbers.

# Step 5: Verify and Test NAT

After generating traffic (ping or web request from PC → 20.0.0.2), check the translation table:

* `R1# show ip nat translations`

## Expected Output Example:

<img width="588" height="72" alt="image" src="https://github.com/user-attachments/assets/2e524286-9b6c-480f-90a4-b20feb12a07d" />

Each internal device is translated to the same public IP but different port numbers.

# Step 6: Verification Commands

<img width="544" height="133" alt="image" src="https://github.com/user-attachments/assets/205e8e55-6637-4679-b67d-462ccd88d603" />

# Troubleshooting Notes

If `show ip nat translations` is empty:

Ensure `ip nat inside` and `ip nat outside` are correctly assigned.

Verify `access-list 1` matches the source IPs.

Make sure there’s an active ping or HTTP request (NAT table populates only when traffic flows).

Check routes on R1 and R2.

Confirm both interfaces are up/up.

# Key Takeaways

* PAT enables many private IPs to share a single public IP using different port numbers.

* Always define inside/outside interfaces before applying NAT rules.

* Both routers must have correct static routes for bidirectional communication.

* Use `show ip nat translations` to verify successful address translation.

# Submission Requirement

<img width="653" height="117" alt="Screenshot 2025-10-08 092007" src="https://github.com/user-attachments/assets/05905fcb-24b1-4c87-9420-56dd34042b20" />
