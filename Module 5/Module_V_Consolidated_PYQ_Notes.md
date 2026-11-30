# Module V -- Consolidated PYQ Answer Notes

**Subject:** Wireless and Mobile Communication\
**Module:** V

> **Diagram instructions:** The diagrams in this file use Mermaid. To
> view them in VS Code, use a Markdown preview extension that supports
> Mermaid. The diagrams are editable and will render in supported
> Markdown viewers.

------------------------------------------------------------------------

## Q1. What is HomeRF? Explain the layer view of HomeRF.

### 1. Introduction

**HomeRF (Home Radio Frequency)** was a wireless networking technology
developed to connect computers, cordless phones, printers and other
electronic devices within a home. It provided wireless communication
without physical network cables.

HomeRF used **SWAP (Shared Wireless Access Protocol)** to support both
voice and data communication.

### 2. Features of HomeRF

1.  Operated in the 2.4 GHz ISM frequency band.
2.  Supported voice and data transmission.
3.  Used Frequency Hopping Spread Spectrum (FHSS).
4.  Supported wireless communication within a home.
5.  Used TDMA for voice and CSMA/CA for data.
6.  Reduced the need for physical cables.

### 3. Layer View of HomeRF

``` mermaid
flowchart TB
    A["Upper Layers<br/>TCP / UDP / IP / Applications"]
    B["HomeRF MAC Layer<br/>TDMA for voice<br/>CSMA/CA for data"]
    C["HomeRF Physical Layer (PHY)<br/>2.4 GHz band<br/>FHSS radio transmission"]
    D["Wireless Medium"]
    A <--> B
    B <--> C
    C <--> D
```

**Physical Layer (PHY)** - Transmits and receives radio signals. -
Operates in the 2.4 GHz ISM band. - Uses FHSS. - Converts digital data
into radio signals.

**MAC Layer (Medium Access Control)** - Controls how devices share the
wireless channel. - **TDMA:** Used for voice; assigns time slots to
devices. - **CSMA/CA:** Used for data; a device checks whether the
channel is free before transmitting.

**Upper Layers** - Protocols such as TCP, UDP and IP work above the
HomeRF layers. - They provide network and application-level
communication.

### 4. Advantages

-   Supports voice and data.
-   Enables wireless home networking.
-   Reduces cable requirements.
-   Frequency hopping helps reduce the effect of interference.

**Hinglish Summary:** HomeRF ek wireless home networking technology thi.
Iska protocol SWAP kehlata hai. PHY layer radio signals transmit karti
hai, aur MAC layer decide karti hai ki kaunsa device kab transmit
karega. Voice ke liye TDMA aur data ke liye CSMA/CA use hota hai.

------------------------------------------------------------------------

## Q2. Draw and explain the protocol architecture of Bluetooth.

### 1. Introduction

Bluetooth protocol architecture defines the layers and protocols that
allow Bluetooth devices to discover each other, establish connections
and exchange information.

### 2. Bluetooth Protocol Architecture

``` mermaid
flowchart TB
    A["Applications and Profiles<br/>Headset, File Transfer, Audio, Keyboard"]
    B["Application Protocols<br/>OBEX, TCS, AT Commands"]
    C["RFCOMM / SDP<br/>Serial communication / Service discovery"]
    D["L2CAP<br/>Logical Link Control and Adaptation"]
    E["HCI<br/>Host Controller Interface"]
    F["LMP<br/>Link Manager Protocol"]
    G["Baseband / Link Controller"]
    H["Bluetooth Radio / Physical Layer"]
    A <--> B
    B <--> C
    C <--> D
    D <--> E
    E <--> F
    F <--> G
    G <--> H
```

*This is a simplified classic Bluetooth BR/EDR protocol architecture.
Not every application uses every protocol.*

### 3. Explanation of Layers and Protocols

**1. Bluetooth Radio Layer** - Lowest layer; transmits and receives
radio signals. - Operates in the 2.4 GHz ISM frequency band. - Uses
frequency hopping to reduce interference.

**2. Baseband / Link Controller** - Controls the physical communication
link. - Handles packet formation and transmission. - Maintains
synchronization between connected devices.

**3. Link Manager Protocol (LMP)** - Establishes and manages Bluetooth
connections. - Handles authentication and encryption. - Controls
power-saving modes and connection configuration.

**4. Host Controller Interface (HCI)** - Provides communication between
the Bluetooth host and controller. - Transfers commands, events and
data.

**5. L2CAP (Logical Link Control and Adaptation Protocol)** - Provides
an interface to higher-level protocols. - Performs segmentation and
reassembly. - Supports protocol multiplexing.

**6. RFCOMM** - Provides serial-port communication over Bluetooth. -
Emulates traditional RS-232 serial cable connections.

**7. SDP (Service Discovery Protocol)** - Helps a device discover
services offered by another Bluetooth device.

**8. Application Protocols and Profiles** - Define Bluetooth use for
specific applications. - Examples include OBEX and profiles such as
Headset and File Transfer.

### 4. Advantages

1.  Supports communication between different devices.
2.  Supports multiple applications.
3.  Provides connection management and security.
4.  Supports voice and data communication.

**Hinglish Summary:** Bluetooth architecture mein har layer ka alag kaam
hota hai. Radio layer signals bhejti hai, Baseband packets manage karta
hai, LMP connection aur security handle karta hai, HCI host aur
controller ko connect karta hai, aur L2CAP upper protocols ko data
transfer karne mein help karta hai.

------------------------------------------------------------------------

## Q3. Explain Bluetooth Protocol Stack in detail.

### 1. Introduction

A Bluetooth protocol stack is a collection of protocols arranged in
different layers. Each layer performs a specific function to establish
wireless communication and transfer data between Bluetooth devices.

### 2. Bluetooth Protocol Stack

``` mermaid
flowchart TB
    A["Applications and Profiles<br/>HFP, A2DP, AVRCP, HID, OPP"]
    B["Application Protocols<br/>OBEX and other protocols"]
    C["RFCOMM / SDP"]
    D["L2CAP"]
    E["HCI"]
    F["LMP"]
    G["Baseband / Link Controller"]
    H["Radio"]
    A <--> B
    B <--> C
    C <--> D
    D <--> E
    E <--> F
    F <--> G
    G <--> H
```

### 3. Important Protocols

  Protocol / Layer   Main function
  ------------------ ------------------------------------------------------
  Radio              Transmits and receives wireless signals.
  Baseband           Handles packet formation, timing and physical links.
  LMP                Manages connections, authentication and encryption.
  HCI                Interface between host and controller.
  L2CAP              Multiplexing, segmentation and reassembly.
  RFCOMM             Serial-port emulation.
  SDP                Discovers available Bluetooth services.
  OBEX               Exchanges objects such as files and contacts.
  Profiles           Define protocol use for specific applications.

### 4. Working of Bluetooth Protocol Stack

1.  The Radio layer transmits data through radio waves.
2.  The Baseband layer organizes data into packets.
3.  LMP establishes and manages the connection.
4.  HCI transfers commands and data between host and controller.
5.  L2CAP prepares data for higher-level protocols.
6.  RFCOMM or other protocols carry application data.
7.  The application or profile uses the received data.

### 5. Important Bluetooth Profiles

  Profile   Purpose
  --------- ----------------------------------------------
  HFP       Hands-free calling
  A2DP      Stereo audio streaming
  AVRCP     Audio/video remote control
  HID       Keyboard and mouse communication
  OPP       Object push, such as contact or file sharing

**Hinglish Summary:** Bluetooth protocol stack ek layered structure hai.
LMP connection manage karta hai, L2CAP data ko organize karta hai,
RFCOMM serial communication provide karta hai aur SDP available services
discover karta hai. Profiles decide karte hain ki Bluetooth kisi
particular application mein kaise use hoga.

**Q2 and Q3 difference:** Q2 mein overall architecture aur layers
explain karni hain. Q3 mein individual protocols aur unke functions
detail mein likhne hain.

------------------------------------------------------------------------

## Q4. Discuss the Ad-hoc Network and why is it used?

**Refer to: Module V -- Topic 4: Ad-hoc Networks** in the topic-wise
notes.

That topic already covers: - Definition and introduction. -
Characteristics and working. - Types: MANET, VANET, WSN and FANET. -
Routing protocols: AODV, DSR and DSDV. - Advantages, disadvantages and
applications. - Why Ad-hoc Networks are used.

------------------------------------------------------------------------

## Q5. Write short notes on the following.

### (a) WPAN

**Refer to: Module V -- Topic 1: IEEE 802.15 -- Wireless Personal Area
Network (WPAN).**

It covers the definition, characteristics, IEEE 802.15 standards,
architecture, advantages, disadvantages and applications.

### (b) 2.5G and 3G Networks

**Refer to: Module V -- Topic 5: 2.5G and 3G Networks.**

It covers GPRS, EDGE, UMTS, WCDMA, CDMA2000, 3G architecture, features
and comparison.

### (c) HomeRF

**Refer to: Module V -- Topic 2: HomeRF.**

It covers HomeRF introduction, features, SWAP protocol, TDMA, CSMA/CA,
advantages and disadvantages. For its layer view, refer to Q1 in this
file.

### (d) Bluetooth Protocol and Stack

Refer to: - **Q2:** Bluetooth Protocol Architecture. - **Q3:** Bluetooth
Protocol Stack in Detail.

------------------------------------------------------------------------

## Q6. Differentiate between Ad-hoc Network and Cellular Network.

### 1. Introduction

An Ad-hoc Network works without fixed infrastructure. Devices
communicate directly or forward data for other devices.

A Cellular Network divides a geographical area into cells. Each cell is
served by a base station.

### 2. Difference Between Ad-hoc and Cellular Networks

  -----------------------------------------------------------------------
  Ad-hoc Network                      Cellular Network
  ----------------------------------- -----------------------------------
  Does not require fixed              Requires base stations and network
  infrastructure.                     infrastructure.

  Devices communicate directly or     Mobile devices communicate through
  through intermediate nodes.         base stations.

  No fixed central controller is      Network is managed by cellular
  generally required.                 infrastructure.

  Network topology changes            Network structure is comparatively
  frequently.                         organized.

  Each device can act as a host and   Mobile devices generally act as
  router.                             users; network nodes route traffic.

  Coverage depends on participating   Provides wide-area coverage through
  nodes.                              multiple cells.

  Routing is distributed among        Routing and mobility are managed by
  devices.                            the cellular network.

  Network formation is quick.         Network deployment requires
                                      infrastructure.

  Battery and bandwidth limitations   Network resources are managed by
  are important challenges.           the operator.

  Example: MANET.                     Example: GSM, 4G LTE and 5G
                                      networks.
  -----------------------------------------------------------------------

### 3. Advantages of Ad-hoc Networks over Cellular Networks

1.  No fixed infrastructure is required.
2.  Can be established quickly in remote areas.
3.  Useful during emergencies and disasters.
4.  Lower initial infrastructure cost.
5.  Supports direct communication between nearby devices.

### 4. Advantages of Cellular Networks over Ad-hoc Networks

1.  Provides wider geographical coverage.
2.  Offers centralized network management.
3.  Supports a large number of subscribers.
4.  Provides better mobility management.
5.  Generally provides more organized security and resource management.

**Conclusion:** Ad-hoc networks are useful where fixed infrastructure is
unavailable, whereas cellular networks are suitable for large-scale
communication with wider coverage.

**Hinglish Summary:** Ad-hoc network mein devices bina base station ke
aapas mein communicate karte hain. Cellular network mein har area ek
cell hota hai aur usko base station handle karta hai. Ad-hoc emergency
aur remote areas ke liye useful hai, jabki cellular network normal
mobile communication ke liye use hota hai.

------------------------------------------------------------------------

## Q7. Write short notes on Firewall and its design principles.

### 1. Introduction to Firewall

A **Firewall** is a network security system that monitors and controls
incoming and outgoing network traffic based on predefined security
rules.

It acts as a protective barrier between a trusted internal network and
an untrusted network, such as the internet.

``` mermaid
flowchart LR
    A["Internet<br/>Untrusted Network"] --> B["Firewall<br/>Traffic Filtering"]
    B --> C["Internal Network<br/>Trusted Devices"]
    B -. "Blocks unauthorized traffic" .-> D["Blocked Traffic"]
```

**Example:** A firewall can block unauthorized users from accessing a
private computer network.

### 2. Functions of Firewall

1.  Controls incoming and outgoing network traffic.
2.  Blocks unauthorized access.
3.  Allows legitimate communication.
4.  Protects internal networks from external threats.
5.  Monitors network connections.
6.  Helps maintain network security.

### 3. Types of Firewalls

**1. Packet Filtering Firewall** - Examines individual data packets. -
Checks source IP, destination IP, port number and protocol. - Allows or
blocks packets according to predefined rules.

**2. Stateful Inspection Firewall** - Monitors active network
connections. - Maintains information about ongoing sessions. - Allows
packets that belong to valid connections.

**3. Application-Level Gateway (Proxy Firewall)** - Works at the
application layer. - Acts as an intermediary between users and external
services. - Inspects application-level traffic.

**4. Next-Generation Firewall (NGFW)** - Provides advanced traffic
inspection. - May include intrusion prevention, application awareness
and threat detection.

### 4. Design Principles of Firewall

**1. All Traffic Must Pass Through the Firewall**

All communication between the internal and external network should pass
through the firewall so that it can be inspected.

**2. Only Authorized Traffic Should Be Allowed**

The firewall should allow only traffic that follows the defined security
policy. Unauthorized traffic should be blocked.

**3. Firewall Must Be Secure**

The firewall itself must be protected against unauthorized access and
attacks. It should be properly configured and maintained.

**4. Default Deny Policy**

By default, traffic should be denied unless it is explicitly permitted
by the security rules.

**5. Logging and Monitoring**

The firewall should maintain logs of network activities, blocked
connections and suspicious traffic.

### 5. Advantages of Firewall

1.  Protects against unauthorized access.
2.  Helps prevent network attacks.
3.  Controls network traffic.
4.  Provides monitoring and logging.
5.  Improves overall network security.

### 6. Limitations of Firewall

1.  Cannot prevent every type of cyberattack.
2.  Incorrect configuration can create security weaknesses.
3.  Cannot fully protect against threats introduced through permitted
    traffic.
4.  May affect network performance when extensive inspection is
    performed.

**Conclusion:** A firewall protects private networks by controlling
traffic according to predefined security policies.

**Hinglish Summary:** Firewall ek security wall ki tarah kaam karta hai.
Ye incoming aur outgoing traffic check karta hai aur decide karta hai ki
kaunsa traffic allow karna hai aur kaunsa block. Iska main principle
hai: authorized traffic allow karo aur unauthorized traffic block karo.

------------------------------------------------------------------------

## Q8. What do you mean by Wireless Home Networking? Write the technologies of Home Area Network.

### 1. Introduction

**Wireless Home Networking** means connecting electronic devices within
a home using wireless communication technologies instead of physical
cables.

It allows computers, smartphones, smart TVs, printers, sensors and other
devices to communicate and share resources.

A Home Area Network (HAN) is a network that connects devices within a
home.

``` mermaid
flowchart TB
    A["Home Wi-Fi Router"]
    A --- B["Laptop"]
    A --- C["Smartphone"]
    A --- D["Smart TV"]
    A --- E["Printer"]
    A --- F["Smart Home Hub"]
    F --- G["Sensors and Smart Lights"]
```

**Example:** Connecting a smartphone, laptop and smart TV to a home
Wi-Fi router.

### 2. Characteristics of Wireless Home Networking

1.  Provides wireless connectivity within a home.
2.  Allows devices to share data and resources.
3.  Reduces the need for physical cables.
4.  Supports multiple devices.
5.  Provides internet access through a wireless router.
6.  Supports home automation and smart devices.

### 3. Technologies Used in Home Area Networks

**1. Wi-Fi (IEEE 802.11)** - Used for high-speed wireless
communication. - Connects smartphones, laptops, smart TVs and
printers. - Provides internet access through a wireless router.

**2. Bluetooth** - Used for short-range communication. - Connects
headphones, speakers, keyboards and smartwatches. - Consumes relatively
less power.

**3. HomeRF** - Developed specifically for wireless home networking. -
Supports voice and data communication. - Uses SWAP protocol and operates
in the 2.4 GHz ISM band.

**4. Zigbee (IEEE 802.15.4-based)** - Designed for low-power wireless
communication. - Used in smart home automation. - Connects sensors,
smart lights and switches. - Supports low-data-rate communication and
mesh networking.

**5. Z-Wave** - Designed mainly for home automation. - Used in smart
locks, sensors, lighting and controllers. - Operates in sub-GHz
frequency bands, depending on the region.

**6. Ethernet** - A wired networking technology. - Connects devices such
as desktop computers, routers and smart TVs. - Provides reliable and
high-speed communication within a home.

### 4. Applications

1.  Sharing internet connections.
2.  Wireless file and printer sharing.
3.  Smart home automation.
4.  Wireless audio and video streaming.
5.  Home security systems.
6.  Remote control of home appliances.

### 5. Advantages

-   Easy installation.
-   Less cable requirement.
-   Supports multiple devices.
-   Provides flexibility and mobility.
-   Useful for home automation.

**Conclusion:** Wireless Home Networking connects devices within a home
using technologies such as Wi-Fi, Bluetooth, Zigbee, HomeRF and Z-Wave.

**Hinglish Summary:** Wireless Home Networking ka matlab ghar ke devices
ko bina cables ke connect karna hai. Jaise Wi-Fi se laptop aur TV
connect karna, Bluetooth se headphones connect karna aur Zigbee se smart
lights control karna.

------------------------------------------------------------------------

## Q9. Draw and explain HIPERLAN/2 protocol stack. Differentiate between HIPERLAN/1 and HIPERLAN/2.

### Part A: HIPERLAN/2 Protocol Stack

### 1. Introduction to HIPERLAN

HIPERLAN stands for **High Performance Radio Local Area Network**.

It is a wireless LAN standard developed by ETSI (European
Telecommunications Standards Institute).

HIPERLAN/2 is a high-speed wireless LAN technology designed to provide
communication between mobile devices and access points. It supports high
data rates and Quality of Service (QoS).

### 2. HIPERLAN/2 Protocol Architecture

HIPERLAN/2 consists of three major layers: 1. Physical Layer (PHY) 2.
Data Link Control Layer (DLC) 3. Convergence Layer (CL)

``` mermaid
flowchart TB
    A["Higher Layers<br/>IP, Ethernet and other network protocols"]
    B["Convergence Layer (CL)<br/>SSCS<br/>Common Part (CP)<br/>Segmentation and Reassembly (SAR)"]
    C["Data Link Control (DLC)<br/>Radio Link Control (RLC)<br/>Error Control (EC)<br/>Medium Access Control (MAC)"]
    D["Physical Layer (PHY)<br/>OFDM radio transmission"]
    E["Wireless Medium"]
    A <--> B
    B <--> C
    C <--> D
    D <--> E
```

### 3. Explanation of HIPERLAN/2 Layers

**1. Physical Layer (PHY)** - Lowest layer of HIPERLAN/2. - Transmits
and receives wireless signals. - Uses OFDM (Orthogonal Frequency
Division Multiplexing). - Supports data rates from 6 Mbps to 54 Mbps. -
Performs modulation, coding and radio transmission.

**2. Data Link Control (DLC) Layer**

The DLC layer manages communication between the Access Point (AP) and
Mobile Terminal (MT).

**A. Medium Access Control (MAC)** - Controls access to the shared
wireless channel. - Uses centralized scheduling. - Allocates
transmission time to different mobile devices. - Uses TDMA/TDD-based
channel access.

**B. Error Control (EC)** - Detects and handles transmission errors. -
Supports error recovery through retransmission. - Helps provide reliable
data communication.

**C. Radio Link Control (RLC)** - Manages radio link connections. -
Handles radio resource control. - Supports association and connection
management.

**3. Convergence Layer (CL)** - Connects higher network protocols with
the DLC layer. - Adapts different network technologies to HIPERLAN/2. -
Supports packet-based and cell-based services. - Performs segmentation
and reassembly of data. - Maps higher-layer service requirements to DLC
services.

The packet-based convergence layer includes: - Service-Specific
Convergence Sublayer (SSCS). - Common Part (CP). - Segmentation and
Reassembly (SAR).

### 4. Features of HIPERLAN/2

1.  Supports data rates up to 54 Mbps.
2.  Uses OFDM technology.
3.  Operates in the 5 GHz frequency band.
4.  Supports Quality of Service (QoS).
5.  Uses centralized channel access through an access point.
6.  Supports different network environments.

### Part B: Difference Between HIPERLAN/1 and HIPERLAN/2

  -----------------------------------------------------------------------
  HIPERLAN/1                          HIPERLAN/2
  ----------------------------------- -----------------------------------
  First generation of HIPERLAN.       Second generation of HIPERLAN.

  Developed for wireless LAN          Developed for high-speed wireless
  communication.                      LAN communication.

  Operates in the 5 GHz band.         Operates in the 5 GHz band.

  Supports data rates up to 23.5      Supports data rates up to 54 Mbps.
  Mbps.                               

  Uses CSMA/CA-based EY-NPMA channel  Uses centralized TDMA/TDD-based
  access.                             channel access.

  Mainly supports ad-hoc              Supports infrastructure-based and
  communication.                      direct communication modes.

  Does not provide the same           Provides QoS support.
  standardized QoS support as         
  HIPERLAN/2.                         

  Uses PHY and data link layers.      Uses PHY, DLC and CL layers.
  -----------------------------------------------------------------------

### 5. Applications of HIPERLAN/2

1.  Wireless broadband communication.
2.  Office and enterprise networking.
3.  Multimedia communication.
4.  Wireless internet access.
5.  High-speed data transmission.

**Conclusion:** HIPERLAN/2 uses PHY, DLC and Convergence layers to
provide high-speed communication and QoS support.

**Hinglish Summary:** HIPERLAN/2 ek high-speed wireless LAN technology
hai. PHY radio signals transmit karta hai, DLC data transfer aur channel
access manage karta hai, aur CL higher network protocols ko DLC ke saath
connect karta hai. Ye OFDM use karta hai aur maximum 54 Mbps data rate
support karta hai.

### HIPERLAN/1 vs HIPERLAN/2 -- Easy Memory Trick

-   HIPERLAN/1 = Up to 23.5 Mbps + EY-NPMA.
-   HIPERLAN/2 = Up to 54 Mbps + OFDM + QoS.

------------------------------------------------------------------------

# Module V -- Final PYQ Revision Checklist

  PYQ     Topic                             Preparation status
  ------- --------------------------------- -------------------------------
  Q1      HomeRF and Layer View             Answered in this file
  Q2      Bluetooth Protocol Architecture   Answered in this file
  Q3      Bluetooth Protocol Stack          Answered in this file
  Q4      Ad-hoc Networks                   Refer to Topic 4 notes
  Q5(a)   WPAN                              Refer to Topic 1 notes
  Q5(b)   2.5G and 3G                       Refer to Topic 5 notes
  Q5(c)   HomeRF                            Refer to Topic 2 notes and Q1
  Q5(d)   Bluetooth Protocol and Stack      Refer to Q2 and Q3
  Q6      Ad-hoc vs Cellular                Answered in this file
  Q7      Firewall and Design Principles    Answered in this file
  Q8      Wireless Home Networking          Answered in this file
  Q9      HIPERLAN/2 and HIPERLAN/1         Answered in this file

## Important Topics to Revise First

1.  Bluetooth protocol architecture and stack.
2.  HomeRF SWAP and its layer architecture.
3.  HIPERLAN/2 protocol stack and comparison with HIPERLAN/1.
4.  Firewall design principles.
5.  Ad-hoc vs Cellular Networks.
6.  Wireless Home Networking technologies.

------------------------------------------------------------------------

**End of Module V PYQ Notes**
