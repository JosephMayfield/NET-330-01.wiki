# 🧠 Tech Journal: Configuring OSPF Routing in Cisco Packet Tracer**

## 📘 Objective
The purpose of this lab was to configure and verify **Open Shortest Path First (OSPF)** routing across a small enterprise network with four routers.  
The goal was to ensure full network connectivity so that the **East PC** could successfully ping the **West PC** through dynamically learned OSPF routes.

---

## ⚙️ Configuration Steps

### 1️⃣ Assign IP Addresses
Each router interface must be configured with the correct IP address and subnet mask according to the network plan.

**Example:**

`Router(config)# interface gig0/0`
`Router(config-if)# ip address 10.26.1.1 255.255.255.248`
`Router(config-if)# no shutdown`

Repeat for all router interfaces (Border, Data Center, East, and West) using the assigned subnets.

**2️⃣ Configure Hostnames**

Set router hostnames to identify ownership and keep your topology organized:

`Router(config)# hostname Joseph-EastRouter`

**3️⃣ Assign IP Addresses to End Devices**

`East PC: 10.26.20.10 / 255.255.255.0, Gateway: 10.26.20.1`

`West PC: 10.26.40.10 / 255.255.255.0, Gateway: 10.26.40.1`

**4️⃣ Enable OSPF and Advertise Networks**

Activate OSPF on each router and advertise all directly connected networks to Area 0.

**Example configuration:**

`Router(config)# router ospf 1`
`Router(config-router)# network 10.26.1.0 0.0.0.7 area 0`
`Router(config-router)# network 10.26.1.20 0.0.0.3 area 0`
`Router(config-router)# network 10.26.1.32 0.0.0.3 area 0`
`Router(config-router)# network 10.26.20.0 0.0.0.255 area 0`
`Router(config-router)# network 10.26.40.0 0.0.0.255 area 0`

Explanation:

`router ospf 1` — Starts OSPF process 1.

`network [address] [wildcard mask] area 0` — Tells OSPF which networks to include in the routing process.

Area 0 is the **backbone area**, where all routers must connect for OSPF to function properly.

5️⃣ **Verify Connectivity**

Once OSPF is configured:

`Router# show ip route`
`Router# show ip ospf neighbor`

You should see all connected networks and OSPF-learned routes.
Finally, ping between the East and West PCs to confirm full connectivity.

🧩**Troubleshooting Entry**
⚠️ **Problem**

Initially, pings from the West PC to the East PC failed.
After checking, the issue was due to misconfigured copper cable connections the interfaces were mixed up and not connected to the correct router ports.

🔍 **Diagnosis**

Using `show ip interface brief` revealed that several interfaces were **administratively down** or had no **assigned IP address** due to incorrect connections.

🛠️ **Solution**

* Reconnected the copper cables correctly between routers.

* Verified interface status with:

`Router# show interfaces`

* Ensured all OSPF networks were properly advertised and visible in the OSPF routing table.

After correcting the physical connections and confirming OSPF network statements, the ping between East and West PCs succeeded.

✅ **Outcome**

Once the OSPF tables updated and all interfaces were properly configured:

* All routers successfully exchanged OSPF routes.

* The East and West PCs could ping each other without issue.

The topology achieved **full OSPF convergence.**

# 📄 Summary

This lab reinforced understanding of:

* Subnetting and assigning router IPs

* Enabling and verifying OSPF routing

* Troubleshooting physical and logical connection issues in Packet Tracer

By following these steps, OSPF can be efficiently configured and troubleshot in future labs or real-world environments.

#📷 Screenshots

**Screenshot #1 – Successful Ping (East → West PC)**

<img width="861" height="102" alt="image" src="https://github.com/user-attachments/assets/164ec044-2e7b-44c2-add6-546a9bb1be09" />

**Screenshot #2 – show ip route on Data Center Router**

<img width="512" height="500" alt="image" src="https://github.com/user-attachments/assets/5fd82f5a-1996-4037-990e-fde4d204bec4" />

**Screenshot #3 – show ip route on East Router**

<img width="512" height="497" alt="image" src="https://github.com/user-attachments/assets/7203a709-5624-47bd-a1ff-1d395a710297" />

**Screenshot #4 – show ip route on West Router**

<img width="512" height="500" alt="image" src="https://github.com/user-attachments/assets/43cad4fb-fef5-40d4-9337-415118fa8ec1" />



