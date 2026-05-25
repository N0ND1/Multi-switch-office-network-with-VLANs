# Multi-Switch Office Network with VLANs

**Project Link:** [View Project](https://learn.nextwork.org/projects/7bd1ccf3-48d6-48be-ac43-73104a9a98be)

**Author:** Nondumiso MyCareer
**Email:** [mycareernondumiso@gmail.com](mailto:mycareernondumiso@gmail.com)


## Project Overview: Segmenting a Multi-Switch Office Network

### Goals and CCNA objectives

I'm building a multi-switch network with different VLANs that can communicate with other similar VLANs. My aim is to understand how a real-time network works and how similar VLANs across switches can communicate with each other securely. This maps to CCNA objectives 2.1 through 2.5.

---

## Building the Network Topology in Packet Tracer

### Placing switches and PCs

In this step, I'm building and setting up my network topology. I am using two switches, namely SW1 and SW2, which are connected to each other using a crossover cable because they are similar devices. Connected to each switch are three PCs, which are connected using copper straight-through cables. I am also setting up IP addresses on each PC so I can ping each one to ensure that there is connectivity and that each PC can communicate with the others.

---

### Understanding default VLAN 1 connectivity

PC1 can reach PC4 because they are in the same subnet and network of 192.168.10.0/24, but it cannot reach PC2 because it is in a different subnet of 192.168.20.0/24. This means that PCs within the same subnet can communicate with each other, but devices in different subnets cannot communicate directly. Although they are not isolated yet, the broadcast frame is still advertised to all PCs because there is no VLAN isolation yet.

---

## Creating VLANs and Assigning Access Ports

### Isolating department traffic

In this step, I'm creating VLANs so that traffic from each VLAN is isolated. This improves security and reduces unnecessary broadcast traffic across the network.

---

### Verifying VLAN isolation with ping tests

When I pinged PC4 from PC1, I saw that the ping was unsuccessful because the PCs are in similar VLANs, but SW1 still has no way to forward VLAN traffic to SW2. So VLAN traffic cannot cross switches yet.

---

## Configuring 802.1Q Trunk Links Between Switches

### Setting up inter-switch trunking

In this step, I will be setting up an 802.1Q trunk, which will allow each switch to carry multiple VLANs over one cable between the switches. This will allow devices in the same VLANs to communicate across switches.

---

### Same-VLAN vs. cross-VLAN ping results

I observed that pings from PC1 directed to PC4, which is in the same VLAN, are successful. However, pings from the same PC directed to VLANs 20 or 30 fail. This is because different VLANs require a router or Layer 3 device with inter-VLAN routing enabled to allow communication between VLANs.

---

## Verifying Switch-to-Switch Connections with CDP and LLDP

### Layer 2 neighbor discovery

In this step, I'm verifying that each switch is connected correctly without needing physical cabling confirmation, so that I can confirm there is proper connectivity between devices.

---

### CDP vs. LLDP: key differences

The main difference is that CDP is only for Cisco devices, while LLDP works across different vendors and devices. Running either command serves a similar purpose, which is to show neighboring devices connected to the switch where the command was run. The protocol that must be explicitly enabled on Cisco devices is LLDP.

---

## Bonus: EtherChannel with LACP and Rapid PVST+ Spanning Tree

### Identifying the root bridge for VLAN 10

In this step, I configured a redundant connection between SW1 and SW3 using two physical links and bundled them into a single logical connection called an EtherChannel using LACP. This allows both links to function as one high-speed, fault-tolerant trunk link carrying multiple VLANs between switches.

Instead of STP treating the two cables as separate paths and potentially blocking one to prevent loops, the switch now sees them as one logical interface. This allows both links to actively forward traffic while still providing redundancy if one link fails.

I then configured the Port-Channel as a trunk so that VLAN traffic can be carried between switches with proper tagging. Finally, I observed how Rapid PVST+ continues to manage loop prevention across the wider topology by selecting root bridges, root ports, and forwarding or blocking ports where necessary, ensuring the network remains stable and loop-free even with multiple switches and redundant paths.

---

## Reflections and Takeaways

### Key tools and concepts

STP, VLANs, EtherChannel, LLDP, CDP, and trunk porting.

### Time and challenges

This project took me approximately 2 hours.

### Looking ahead

I did this project today to learn how to configure VLANs, how EtherChannel works, how trunk porting works, and the difference between CDP and LLDP, as well as LACP.


*Built with NextWork - View this project on NextWork*
