# Cisco-Packet-tracer
Cisco Packet Tracer Home Lab: Basic Network Simulation

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Networking-blue)
![Goal](https://img.shields.io/badge/Goal-SOC%20Analyst-success)

## 📌 Overview

Networking is the first thing an aspiring SOC Analyst should learn. To recognize abnormal behavior, you first need to understand normal behavior.

In this lab, I installed Cisco Packet Tracer, connected devices to a switch, configured IP addresses and tested connectivity.

## 🎯 Objectives

- Build a simple local area network (LAN)
- Assign static IPv4 addresses
- Verify communication between devices

## 🗺️ Topology

```text
   [PC0]                      [PC1]
192.168.1.10              192.168.1.11
      \                       /
       \                     /
        +----[ Switch0 ]----+
```

## ⚙️ IP Addressing

| Device | Interface     | IP Address   | Subnet Mask   |
|--------|---------------|--------------|---------------|
| PC0    | FastEthernet0 | 192.168.1.10 | 255.255.255.0 |
| PC1    | FastEthernet0 | 192.168.1.11 | 255.255.255.0 |

## 🛠️ Steps

1. Add one switch (for example, a 2960) and two PCs to the workspace.
2. Connect each PC to the switch with a **copper straight-through** cable.
3. On each PC, open **Desktop → IP Configuration** and enter the address and mask.
4. Wait for the link lights to turn green.
5. On PC0, open **Desktop → Command Prompt** and test the connection.

## ✅ Connectivity Test

Check the configuration on PC0:

```bash
ipconfig
```

Ping PC1 from PC0:

```bash
ping 192.168.1.11
```

A successful test shows replies from `192.168.1.11` with `0% loss`. The first request may time out while ARP resolves the address.

View the learned addresses:

```bash
arp -a
```

On the switch (**CLI** tab):

```text
Switch> enable
Switch# show mac address-table
Switch# show ip interface brief
```

## 📸 Screenshots

![Network topology](screenshots/topology.png)
![Successful ping](screenshots/ping-test.png)

## 🧠 What I Learned

- A switch forwards frames using MAC addresses.
- Devices on the same subnet can communicate without a router.
- Knowing what normal traffic looks like helps identify anomalies.

## 🚀 Next Steps

- Add a router and connect two networks
- Configure VLANs
- Explore ARP and ICMP packets in Simulation Mode
