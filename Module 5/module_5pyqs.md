
### Q1. What is HomeRF? Explain the layer view of HomeRF.
1. Introduction
HomeRF (Home Radio Frequency) was a wireless networking technology developed to connect computers, cordless phones, printers and other electronic devices within a home.

It was designed to provide wireless communication without requiring physical network cables.

HomeRF used SWAP (Shared Wireless Access Protocol) to support both voice and data communication.
2. Features of HomeRF
1. Operated in the 2.4 GHz ISM frequency band.
2. Supported both voice and data transmission.
3. Used Frequency Hopping Spread Spectrum (FHSS).
4. Supported wireless communication within a home.
5. Used TDMA for voice and CSMA/CA for data.
6. Reduced the need for physical cables.
3. Layer View of HomeRF
HomeRF SWAP mainly defines two lower layers of communication:

![alt text](image-9.png)


1. Physical Layer (PHY)
- It is responsible for transmitting and receiving radio signals.
- Operates in the 2.4 GHz ISM band.
- Uses Frequency Hopping Spread Spectrum (FHSS).
- Converts digital data into radio signals for wireless transmission.
2. MAC Layer (Medium Access Control)

The MAC layer controls how devices access and share the wireless communication channel.

It uses two techniques:
- TDMA: Used for voice communication. It assigns specific time slots to devices.
- CSMA/CA: Used for data communication. A device checks whether the channel is free before transmitting.
3. Upper Layers
- Existing protocols such as TCP, UDP and IP work above the HomeRF layers.
- They provide network and application-level communication.
- They allow computers to exchange data over the HomeRF network.
4. Advantages of HomeRF
- Supports both voice and data.
- Easy wireless home networking.
- Reduces cable requirements.
- Uses frequency hopping to help reduce interference.
Hinglish Summary: HomeRF ek wireless home networking technology thi. Iska protocol SWAP kehlata hai. Iske do main layers hain: PHY layer, jo radio signals transmit karti hai, aur MAC layer, jo decide karti hai ki kaunsa device kab transmit karega. Voice ke liye TDMA aur data ke liye CSMA/CA use hota hai.

Marmara University Catalogue

Q2. Draw and explain the protocol architecture of Bluetooth.
1. Introduction
Bluetooth protocol architecture defines the different layers and protocols that allow Bluetooth devices to discover each other, establish connections and exchange information.

It consists of lower-level protocols for radio communication and upper-level protocols for data transfer and applications.

2. Bluetooth Protocol Architecture
Applications and Profiles
![alt text](image-10.png)

This is a simplified classic Bluetooth BR/EDR protocol architecture. Not every application uses every protocol.
3. Explanation of Layers and Protocols
1. Bluetooth Radio Layer
- It is the lowest layer of Bluetooth architecture.
- Handles transmission and reception of radio signals.
- Operates in the 2.4 GHz ISM frequency band.
- Uses frequency hopping to reduce interference.
2. Baseband / Link Controller
- Controls the physical communication link between Bluetooth devices.
- Handles packet formation and transmission.
- Maintains synchronization between connected devices.
- Supports different types of logical communication links.
3. Link Manager Protocol (LMP)
- Establishes and manages Bluetooth connections.
- Handles device authentication and encryption.
- Controls power-saving modes.
- Manages connection configuration.
4. Host Controller Interface (HCI)
- Provides communication between the Bluetooth host and controller.
- Transfers commands, events and data.
- Allows hardware and software from different manufacturers to work together.
5. L2CAP (Logical Link Control and Adaptation Protocol)
- Provides an interface to higher-level protocols.
- Performs data segmentation and reassembly.
- Supports protocol multiplexing.
- Helps multiple applications share a Bluetooth connection.
6. RFCOMM
- Provides serial-port communication over Bluetooth.
- Emulates traditional RS-232 serial cable connections.
- Used by applications requiring serial communication.
7. SDP (Service Discovery Protocol)
- Helps a Bluetooth device discover services offered by another device.
- For example, a phone can discover whether a nearby device supports audio or file-transfer services.
8. Application Protocols and Profiles
- Define how Bluetooth is used for specific applications.
- Examples include OBEX for object exchange and profiles such as Headset and File Transfer.
4. Advantages of Bluetooth Protocol Architecture
1. Provides communication between different devices.
2. Supports multiple applications.
3. Provides connection management and security.
4. Supports voice and data communication.
5. Makes Bluetooth devices interoperable.
Hinglish Summary: Bluetooth architecture mein har layer ka alag kaam hota hai. Radio layer signals bhejti hai, Baseband packets manage karta hai, LMP connection aur security handle karta hai, HCI host aur controller ko connect karta hai, aur L2CAP upper protocols ko data transfer karne mein help karta hai.




Q3. Explain Bluetooth Protocol Stack in detail.
1. Introduction
A Bluetooth protocol stack is a collection of protocols arranged in different layers. Each layer performs a specific function to establish wireless communication and transfer data between Bluetooth devices.

It provides a standard method for devices from different manufacturers to communicate with each other.
2. Bluetooth Protocol Stack

![alt text](image-11.png)

3. Explanation of Important Protocols
Protocol / Layer	Main function
Radio	Transmits and receives wireless signals.
Baseband	Handles packet formation, timing and physical links.
LMP	Manages connections, authentication and encryption.
HCI	Provides interface between host and controller.
L2CAP	Performs multiplexing, segmentation and reassembly.
RFCOMM	Provides serial-port emulation.
SDP	Discovers available Bluetooth services.
OBEX	Supports exchange of objects such as files and contacts.
Profiles	Define how protocols are used for specific applications.

1. Working of Bluetooth Protocol Stack
2. The Bluetooth radio layer transmits data through radio waves.
3. The Baseband layer organizes data into packets.
4. LMP establishes and manages the connection.
5. HCI transfers commands and data between the host and controller.
6. L2CAP prepares data for higher-level protocols.
7. RFCOMM or other protocols carry application data.
8. The application or profile uses the received data.
9. Important Bluetooth Profiles
A Bluetooth profile defines the rules for using Bluetooth protocols for a particular application.
Profile	Purpose
HFP	Hands-free calling
A2DP	Stereo audio streaming
AVRCP	Audio/video remote control
HID	Keyboard and mouse communication
OPP	Object push, such as contact or file sharing

1. Advantages
- Supports different types of devices.
- Provides reliable communication.
- Supports audio and data transfer.
- Provides security and authentication.
- Allows different applications to share the same wireless technology.
Hinglish Summary: Bluetooth protocol stack ek layered structure hai. Har protocol ka apna kaam hota hai. Jaise LMP connection manage karta hai, L2CAP data ko organize karta hai, RFCOMM serial communication provide karta hai aur SDP available services discover karta hai. Profiles decide karte hain ki Bluetooth kisi particular application mein kaise use hoga.

Apple Developer+2
Q2 and Q3 difference: Q2 mein overall architecture ka diagram aur layers explain karni hain. Q3 mein protocol stack ke individual protocols aur unke functions detail mein likhne hain.

Q4. Discuss the Ad-hoc Network and why is it used?
Already covered in previous notes
Refer to Module V – Topic 4: Ad-hoc Networks.

The following points are already covered there:
- Definition and introduction of Ad-hoc Networks.
- Characteristics and working.
- Types: MANET, VANET, WSN and FANET.
- Routing protocols: AODV, DSR and DSDV.
- Advantages, disadvantages and applications.
- Why Ad-hoc Networks are used.
No need to prepare this answer again.

Q5. Write short notes on the following.
(a) WPAN
Already covered
Refer to Module V – Topic 1: IEEE 802.15 – Wireless Personal Area Network (WPAN).

It includes the definition, characteristics, IEEE 802.15 standards, architecture, advantages, disadvantages and applications.
(b) 2.5G and 3G Networks
Already covered
Refer to Module V – Topic 5: 2.5G and 3G Networks.

It includes GPRS, EDGE, UMTS, WCDMA, CDMA2000, 3G architecture, features and comparison.
(c) HomeRF
Already covered
Refer to Module V – Topic 2: HomeRF.

It includes HomeRF introduction, features, SWAP protocol, TDMA, CSMA/CA, advantages and disadvantages.

For its layer view, refer to Q1 in this consolidated PYQ file.
(d) Bluetooth Protocol and Stack
Already covered in this file
Refer to:
- Q2: Bluetooth Protocol Architecture.
- Q3: Bluetooth Protocol Stack in Detail.
These answers cover the architecture, protocols and their functions.

Q6. Differentiate between Ad-hoc Network and Cellular Network.
1. Introduction
An Ad-hoc Network is a wireless network that works without fixed infrastructure. Devices communicate directly with each other and may forward data for other devices.

A Cellular Network is a wireless communication system in which a geographical area is divided into cells. Each cell is served by a base station.
2. Difference Between Ad-hoc and Cellular Networks
Ad-hoc Network	Cellular Network
Does not require fixed infrastructure.	Requires base stations and network infrastructure.
Devices communicate directly or through intermediate nodes.	Mobile devices communicate through base stations.
No fixed central controller is generally required.	Network is managed by cellular infrastructure.
Network topology changes frequently.	Network structure is comparatively organized.
Each device can act as a host and router.	Mobile devices generally act as users, while network nodes route traffic.
Limited coverage depending on participating nodes.	Provides wide-area coverage through multiple cells.
Routing is distributed among devices.	Routing and mobility are managed by the cellular network.
Network formation is quick.	Network deployment requires infrastructure.
Battery and bandwidth limitations are important challenges.	Network resources are managed by the operator.
Example: MANET.	Example: GSM, 4G LTE and 5G networks.

3. Advantages of Ad-hoc Networks over Cellular Networks
1. No fixed infrastructure is required.
2. Can be established quickly in remote areas.
3. Useful during emergencies and disasters.
4. Lower initial infrastructure cost.
5. Supports direct communication between nearby devices.
4. Advantages of Cellular Networks over Ad-hoc Networks
1. Provides wider geographical coverage.
2. Offers centralized network management.
3. Supports a large number of subscribers.
4. Provides better mobility management.
5. Generally provides more organized security and resource management.
Conclusion: Ad-hoc networks are useful where fixed infrastructure is unavailable, whereas cellular networks are suitable for large-scale communication with wider coverage.

Hinglish Summary: Ad-hoc network mein devices bina base station ke aapas mein communicate karte hain. Cellular network mein har area ek cell hota hai aur usko base station handle karta hai. Ad-hoc emergency aur remote areas ke liye useful hai, jabki cellular network normal mobile communication ke liye use hota hai.

Q7. Write short notes on Firewall and its design principles.
1. Introduction to Firewall
A Firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It acts as a protective barrier between a trusted internal network and an untrusted network, such as the internet.


![alt text](image-12.png)


Example: A firewall can block unauthorized users from accessing a private computer network.
2. Functions of Firewall
1. Controls incoming and outgoing network traffic.
2. Blocks unauthorized access.
3. Allows legitimate communication.
4. Protects internal networks from external threats.
5. Monitors network connections.
6. Helps maintain network security.
3. Types of Firewalls
1. Packet Filtering Firewall
- Examines individual data packets.
- Checks source IP, destination IP, port number and protocol.
- Allows or blocks packets according to predefined rules.
2. Stateful Inspection Firewall
- Monitors active network connections.
- Maintains information about ongoing sessions.
- Allows packets that belong to valid connections.
3. Application-Level Gateway (Proxy Firewall)
- Works at the application layer.
- Acts as an intermediary between users and external services.
- Inspects application-level traffic.
4. Next-Generation Firewall (NGFW)
- Provides advanced traffic inspection.
- May include intrusion prevention, application awareness and threat detection.
- Offers more security features than traditional packet filtering.
4. Design Principles of Firewall
The important principles of firewall design are:

1. All Traffic Must Pass Through the Firewall

All communication between the internal network and external network should pass through the firewall so that it can be inspected.

2. Only Authorized Traffic Should Be Allowed

The firewall should allow only traffic that follows the defined security policy. Unauthorized traffic should be blocked.

3. Firewall Must Be Secure

The firewall itself must be protected against unauthorized access and attacks. It should be properly configured and maintained.

4. Default Deny Policy

By default, traffic should be denied unless it is explicitly permitted by the security rules. This reduces unnecessary access.

5. Logging and Monitoring

The firewall should maintain logs of network activities, blocked connections and suspicious traffic to help detect security problems.
5. Advantages of Firewall
1. Protects against unauthorized access.
2. Helps prevent network attacks.
3. Controls network traffic.
4. Provides monitoring and logging.
5. Improves overall network security.
6. Limitations of Firewall
1. Cannot prevent every type of cyberattack.
2. Incorrect configuration can create security weaknesses.
3. Cannot fully protect against threats introduced through permitted traffic.
4. May affect network performance when extensive inspection is performed.
Conclusion: A firewall is an important network security mechanism that protects private networks by controlling traffic according to predefined security policies.

Hinglish Summary: Firewall ek security wall ki tarah kaam karta hai. Ye incoming aur outgoing traffic check karta hai aur decide karta hai ki kaunsa traffic allow karna hai aur kaunsa block. Iska main principle hai: authorized traffic allow karo aur unauthorized traffic block karo.



Q8. What do you mean by Wireless Home Networking? Write the technologies of Home Area Network.
1. Introduction
Wireless Home Networking refers to connecting different electronic devices within a home using wireless communication technologies instead of physical cables.

It allows computers, smartphones, smart TVs, printers, sensors and other devices to communicate and share resources.

A Home Area Network (HAN) is a network that connects devices within a home.


![alt text](image-13.png)

Example: Connecting a smartphone, laptop and smart TV to a home Wi-Fi router.
2. Characteristics of Wireless Home Networking
1. Provides wireless connectivity within a home.
2. Allows devices to share data and resources.
3. Reduces the need for physical cables.
4. Supports multiple devices.
5. Provides internet access through a wireless router.
6. Supports home automation and smart devices.
3. Technologies Used in Home Area Networks
1. Wi-Fi (IEEE 802.11)
- Used for high-speed wireless communication.
- Connects smartphones, laptops, smart TVs and printers.
- Provides internet access through a wireless router.
- Commonly used in modern homes.
2. Bluetooth (IEEE 802.15.1 historically)
- Used for short-range communication.
- Connects headphones, speakers, keyboards and smartwatches.
- Consumes relatively less power.
3. HomeRF
- Developed specifically for wireless home networking.
- Supports both voice and data communication.
- Uses SWAP protocol.
- Operates in the 2.4 GHz ISM band.
4. Zigbee (IEEE 802.15.4-based)
- Designed for low-power wireless communication.
- Used in smart home automation.
- Connects devices such as sensors, smart lights and switches.
- Supports low-data-rate communication and mesh networking.
5. Z-Wave
- A wireless technology designed mainly for home automation.
- Used in smart locks, sensors, lighting and controllers.
- Operates in sub-GHz frequency bands, depending on the region.
6. Ethernet
- A wired networking technology.
- Used to connect devices such as desktop computers, routers and smart TVs.
- Provides reliable and high-speed communication within a home.
4. Applications of Wireless Home Networking
1. Sharing internet connections.
2. Wireless file and printer sharing.
3. Smart home automation.
4. Wireless audio and video streaming.
5. Home security systems.
6. Remote control of home appliances.
5. Advantages
- Easy installation.
- Less cable requirement.
- Supports multiple devices.
- Provides flexibility and mobility.
- Useful for home automation.
Conclusion: Wireless Home Networking connects electronic devices within a home using technologies such as Wi-Fi, Bluetooth, Zigbee, HomeRF and Z-Wave. It provides convenient communication and resource sharing.

Hinglish Summary: Wireless Home Networking ka matlab ghar ke devices ko bina cables ke connect karna hai. Jaise Wi-Fi se laptop aur TV connect karna, Bluetooth se headphones connect karna aur Zigbee se smart lights control karna.

### Q9. Draw and explain HIPERLAN/2 protocol stack. Differentiate between HIPERLAN/1 and HIPERLAN/2.
#### **Part A: HIPERLAN/2 Protocol Stack**
1. Introduction to HIPERLAN
HIPERLAN stands for High Performance Radio Local Area Network.

It is a wireless LAN standard developed by ETSI (European Telecommunications Standards Institute).

HIPERLAN/2 is a high-speed wireless LAN technology designed to provide communication between mobile devices and access points.

It supports high data rates, quality of service (QoS) and different types of network connections.
2. HIPERLAN/2 Protocol Architecture
HIPERLAN/2 consists of three major layers:
1. Physical Layer (PHY)
2. Data Link Control Layer (DLC)
3. Convergence Layer (CL)


![alt text](image-14.png)


1. Explanation of HIPERLAN/2 Layers
2. Physical Layer (PHY)
- It is the lowest layer of HIPERLAN/2.
- Responsible for transmitting and receiving wireless signals.
- Uses OFDM (Orthogonal Frequency Division Multiplexing).
- Supports data rates from 6 Mbps to 54 Mbps.
- Performs modulation, coding and radio transmission.
1. Data Link Control (DLC) Layer

The DLC layer manages communication between the Access Point (AP) and Mobile Terminal (MT).

It consists of three main sublayers:

A. Medium Access Control (MAC)
- Controls access to the shared wireless channel.
- Uses centralized scheduling.
- Allocates transmission time to different mobile devices.
- Uses TDMA/TDD-based channel access.
B. Error Control (EC)
- Detects and handles transmission errors.
- Supports error recovery through retransmission.
- Helps provide reliable data communication.
C. Radio Link Control (RLC)
- Manages radio link connections.
- Handles radio resource control.
- Supports association and connection management.
- Helps maintain communication between mobile terminals and access points.
3. Convergence Layer (CL)
- Connects higher network protocols with the DLC layer.
- Adapts different network technologies to HIPERLAN/2.
- Supports packet-based and cell-based services.
- Performs segmentation and reassembly of data.
- Helps map higher-layer service requirements to the services provided by the DLC layer.
The packet-based convergence layer includes:
- Service-Specific Convergence Sublayer (SSCS).
- Common Part (CP).
- Segmentation and Reassembly (SAR).
4. Features of HIPERLAN/2
1. Supports data rates up to 54 Mbps.
2. Uses OFDM technology.
3. Operates in the 5 GHz frequency band.
4. Supports Quality of Service (QoS).
5. Uses centralized channel access through an access point.
6. Supports different network environments.
Part B: Difference Between HIPERLAN/1 and HIPERLAN/2
HIPERLAN/1	HIPERLAN/2
First generation of HIPERLAN.	Second generation of HIPERLAN.
Developed for wireless LAN communication.	Developed for high-speed wireless LAN communication.
Operates in the 5 GHz band.	Operates in the 5 GHz band.
Supports data rates up to 23.5 Mbps.	Supports data rates up to 54 Mbps.
Uses CSMA/CA-based EY-NPMA channel access.	Uses centralized TDMA/TDD-based channel access.
Mainly supports ad-hoc communication.	Supports infrastructure-based and direct communication modes.
Does not provide the same standardized QoS support as HIPERLAN/2.	Provides QoS support.
Uses PHY and data link layers.	Uses PHY, DLC and CL layers.

5. Applications of HIPERLAN/2
1. Wireless broadband communication.
2. Office and enterprise networking.
3. Multimedia communication.
4. Wireless internet access.
5. High-speed data transmission.
Conclusion: HIPERLAN/2 is an advanced wireless LAN technology that uses PHY, DLC and Convergence layers to provide high-speed communication and QoS support.

Hinglish Summary: HIPERLAN/2 ek high-speed wireless LAN technology hai. Iske teen main layers hain:
- PHY – Radio signals transmit karta hai.
- DLC – Data transfer, channel access aur error control manage karta hai.
- CL – Higher network protocols ko DLC layer ke saath connect karta hai.
Ye OFDM use karta hai aur maximum 54 Mbps data rate support karta hai.
HIPERLAN/1 vs HIPERLAN/2 – Easy Memory Trick
- HIPERLAN/1 = Up to 23.5 Mbps + EY-NPMA.
- HIPERLAN/2 = Up to 54 Mbps + OFDM + QoS.

ETSI+3

Module V – Final PYQ Revision Checklist
Here is the status of all nine questions:
PYQ	Topic	Status
Q1	HomeRF and Layer View	Answered
Q2	Bluetooth Protocol Architecture	Answered
Q3	Bluetooth Protocol Stack	Answered
Q4	Ad-hoc Networks	Refer to Topic 4
Q5(a)	WPAN	Refer to Topic 1
Q5(b)	2.5G and 3G	Refer to Topic 5
Q5(c)	HomeRF	Refer to Topic 2 and Q1
Q5(d)	Bluetooth Protocol and Stack	Refer to Q2 and Q3
Q6	Ad-hoc vs Cellular	Answered
Q7	Firewall and Design Principles	Answered
Q8	Wireless Home Networking	Answered
Q9	HIPERLAN/2 and HIPERLAN/1	Answered

Important topics to revise first
1. Bluetooth protocol architecture and stack.
2. HomeRF SWAP and its layer architecture.
3. HIPERLAN/2 protocol stack and comparison with HIPERLAN/1.
4. Firewall design principles.
5. Ad-hoc vs Cellular Networks.
6. Wireless Home Networking technologies.
Technical references: ETSI HIPERLAN/2 specifications, Bluetooth SIG architecture specifications, NIST Bluetooth security guidance and network-security references. The notes are simplified for university examination preparation.

Module V PYQ preparation is complete for the questions listed above.