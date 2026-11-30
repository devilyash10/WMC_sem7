# **Module V – Topic 4: Ad-hoc Networks**

## **1. Introduction to Ad-hoc Networks**

An **Ad-hoc Network** is a wireless network in which devices communicate directly with each other without requiring a fixed infrastructure, such as a router, access point or base station.

In this network, every device can communicate with nearby devices. Some devices can also forward data for other devices.

Ad-hoc networks are temporary and can be created whenever required.

![alt text](image-19.png)

**Example:** Suppose a group of people are in an area without internet or mobile network coverage. Their devices can form an ad-hoc network and communicate with each other.

## **2. Characteristics of Ad-hoc Networks**

1\. **Infrastructure-less:** No fixed router, access point or base station is required.

2\. **Self-organizing:** Devices can automatically form and manage the network.

3\. **Dynamic Topology:** Devices can move freely, so network connections may change frequently.

4\. **Multi-hop Communication:** Data can travel through multiple devices to reach its destination.

5\. **Distributed Network:** Network management is shared among participating devices.

6\. **Limited Resources:** Devices generally have limited battery power, processing capability and wireless bandwidth.

7\. **Temporary Network:** It can be created whenever required and removed after use.

## **3. Working of Ad-hoc Networks**

Ad-hoc networks work through direct wireless communication between devices.

The working process is as follows:

1\. **Network Formation:** Nearby wireless devices discover each other and form a network.

2\. **Node Discovery:** Each device identifies other available devices.

3\. **Route Establishment:** If the destination device is not directly reachable, a suitable route is established through intermediate devices.

4\. **Data Transmission:** Data is transmitted from the source device to the destination, possibly through multiple nodes.

5\. **Route Maintenance:** When a device moves or a connection breaks, the network finds another available route.

![alt text](image-20.png)

**Example:** If device A wants to send data to device D but cannot reach it directly, the data may travel through B and C.

A → B → C → D

Here, B and C act as intermediate nodes.

## **4. Types of Ad-hoc Networks**

There are several types of ad-hoc networks:

### **1. MANET (Mobile Ad-hoc Network)**

![alt text](image-21.png)

- A MANET consists of mobile devices that communicate wirelessly without fixed infrastructure.
- Nodes can move freely.
- Network topology changes frequently.
- Each device can act as both a host and a router.

**Example:** Communication between soldiers in a battlefield.

### **2. VANET (Vehicular Ad-hoc Network)**

![alt text](image-22.png)

- VANET is an ad-hoc network formed between vehicles.
- Vehicles communicate with other vehicles and sometimes roadside infrastructure.
- It helps improve road safety and traffic management.

**Example:** Vehicles sharing accident warnings and traffic information.

### **3. Wireless Sensor Network (WSN)**

![alt text](image-23.png)

- It consists of multiple small wireless sensor nodes.
- Sensors collect information from the surrounding environment.
- They communicate with each other or forward data to a sink or gateway.
- Used for monitoring and collecting environmental information.

**Example:** Temperature and humidity monitoring in agricultural fields.

### **4. Flying Ad-hoc Network (FANET)**

- A FANET consists of multiple unmanned aerial vehicles (UAVs), such as drones.
- Drones communicate wirelessly with each other.
- The network can change quickly because drones move in different directions.

**Example:** Multiple drones coordinating during disaster rescue operations.

## **5. Ad-hoc Network Routing Protocols**

Routing protocols are used to find paths between devices so that data can reach its destination.

Some important routing protocols are:

### **1. AODV (Ad-hoc On-demand Distance Vector)**

- It is a reactive routing protocol.
- A route is created only when required.
- It uses Route Request (RREQ) and Route Reply (RREP) messages.
- It reduces unnecessary routing information.

### **2. DSR (Dynamic Source Routing)**

- It is also a reactive routing protocol.
- The complete route is included in the packet header.
- It uses route discovery and route maintenance.
- It is suitable for smaller ad-hoc networks.

### **3. DSDV (Destination-Sequenced Distance Vector)**

- It is a proactive routing protocol.
- Each node maintains routing information about destinations.
- It uses sequence numbers to identify fresh routes and avoid routing loops.
- Routing tables are periodically updated.

### **Difference Between Routing Protocols**

| AODV                          | DSR                                        | DSDV                                     |
| ----------------------------- | ------------------------------------------ | ---------------------------------------- |
| Reactive                      | Reactive                                   | Proactive                                |
| Route created when needed     | Route discovered when needed               | Routes maintained continuously           |
| Uses routing tables           | Uses source routing                        | Uses routing tables                      |
| Uses RREQ and RREP            | Uses route discovery and route maintenance | Uses sequence numbers                    |
| Suitable for dynamic networks | Suitable for smaller networks              | Useful when routes are needed frequently |

## **6. Advantages of Ad-hoc Networks**

1. No fixed infrastructure is required.
2. Easy and quick network formation.
3. Low installation cost.
4. Supports communication in remote areas.
5. Flexible and self-organizing.
6. Useful during emergencies and disasters.

## **7. Disadvantages of Ad-hoc Networks**

1. Limited communication range.
2. Network connections may frequently break due to node movement.
3. Limited battery power of devices.
4. Security risks due to the absence of centralized control.
5. Routing becomes difficult in highly dynamic networks.
6. Network performance may decrease as the number of devices increases.

## **8. Applications of Ad-hoc Networks**

![alt text](image-24.png)


- **Military Communication:** Communication between soldiers in areas without network infrastructure.
- **Disaster Management:** Communication during earthquakes, floods and other emergencies.
- **Vehicular Communication:** Exchange of traffic and safety information between vehicles.
- **Healthcare:** Communication between portable medical devices.
- **Remote Areas:** Communication where normal network infrastructure is unavailable.
- **Drone Communication:** Coordination between multiple drones.

## **9. Difference Between Infrastructure Network and Ad-hoc Network**

| Infrastructure Network                         | Ad-hoc Network                          |
| ---------------------------------------------- | --------------------------------------- |
| Requires a fixed access point or base station. | Does not require fixed infrastructure.  |
| Centralized management is generally used.      | Distributed management is used.         |
| Network topology is relatively stable.         | Network topology can change frequently. |
| Installation may require infrastructure.       | Can be created quickly.                 |
| Example: Wi-Fi network using a router.         | Example: MANET.                         |

## **Quick Hinglish Summary**

Ad-hoc network ek aisa wireless network hai jisme devices bina kisi router, access point ya base station ke directly communicate kar sakte hain.

**Example:** Maan lo kuch soldiers kisi remote area mein hain jahan mobile network nahi hai. Unke devices aapas mein ek network bana kar communication kar sakte hain.

Important characteristics:

- Infrastructure ki zarurat nahi.
- Self-organizing network hota hai.
- Devices move kar sakte hain.
- Network topology frequently change hoti hai.
- Multi-hop communication possible hai.

**Multi-hop ka matlab:** Agar A ko D tak data bhejna hai aur direct connection nahi hai, toh data B aur C ke through ja sakta hai.

Important types:

- MANET – Mobile devices.
- VANET – Vehicles.
- WSN – Wireless sensors.
- FANET – Flying drones.

Important routing protocols:

- AODV – Reactive.
- DSR – Reactive.
- DSDV – Proactive.

**Yaad rakhna:** Ad-hoc Network = No fixed infrastructure + Self-organizing + Multi-hop communication.

## **Important Questions for Exams**

1. Define Ad-hoc Network. Explain its characteristics and applications.
2. Explain the architecture and working of MANET.
3. Explain different types of Ad-hoc Networks.
4. Explain AODV, DSR and DSDV routing protocols.
5. Differentiate between infrastructure-based and infrastructure-less networks.
6. Explain the advantages and disadvantages of Ad-hoc Networks.

Topic 4 completed

**Next topic: 2.5G and 3G Networks.**