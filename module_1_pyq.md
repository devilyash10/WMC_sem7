# **Module I – Previous Year Questions (PYQs)**

Below are the four answers in simple English, with proper headings and exam-ready explanations. The answers are detailed enough for university examinations without unnecessary theory.

# **Q1. Define different generations of wireless networks.**

**Answer:**

## **Introduction**

Wireless communication has developed through different generations to improve communication speed, voice quality, network capacity and data services.

These generations are classified as 1G, 2G, 3G, 4G and 5G.

## **1. First Generation (1G)**

- Introduced during the 1980s.
- Used analog signals for communication.
- Mainly supported voice calls.
- Had poor voice quality and limited network capacity.
- Security was weak.

**Technologies:** AMPS, NMT and TACS.

## **2. Second Generation (2G)**

- Introduced during the early 1990s.
- Replaced analog communication with digital communication.
- Improved voice quality and security.
- Introduced SMS and basic data services.
- Supported better network capacity.

**Technologies:** GSM and IS-95.

**Enhancements:** GPRS (2.5G) and EDGE (2.75G).

## **3. Third Generation (3G)**

- Introduced mobile internet and improved data communication.
- Supported video calling and multimedia services.
- Provided higher data rates than 2G.
- Supported email, web browsing and online applications.

**Technologies:** UMTS, WCDMA and CDMA2000.

## **4. Fourth Generation (4G)**

- Designed for high-speed mobile broadband.
- Uses an IP-based network architecture.
- Supports HD video streaming and online gaming.
- Provides higher data rates and lower latency than 3G.

**Technologies:** LTE and LTE-Advanced.

## **5. Fifth Generation (5G)**

- Provides enhanced mobile broadband and improved network performance.
- Supports very low-latency communication in suitable deployments.
- Connects a large number of IoT devices.
- Supports smart cities, connected vehicles and industrial automation.
- Uses advanced technologies such as Massive MIMO and beamforming.

**Technology:** 5G NR (New Radio).

## **Comparison of Different Generations**

| Generation | Main Feature                      | Technology |
| ---------- | --------------------------------- | ---------- |
| 1G         | Analog voice                      | AMPS       |
| 2G         | Digital voice and SMS             | GSM        |
| 3G         | Mobile internet and video calling | UMTS       |
| 4G         | High-speed broadband              | LTE        |
| 5G         | Enhanced broadband and IoT        | 5G NR      |

**Conclusion:** Wireless communication has evolved from analog voice communication in 1G to high-speed broadband, IoT and low-latency services in 5G. Each generation has improved communication speed, capacity and user experience.

# **Q2. Explain Path Loss Modelling and Signal Coverage.**

**Answer:**

## **1. Path Loss Modelling**

### **Definition**

Path Loss is the reduction in signal power when a radio wave travels from the transmitter to the receiver.

As the distance between the transmitter and receiver increases, the received signal power generally decreases.

Path Loss Modelling is used to mathematically estimate this reduction in signal strength.

### **Causes of Path Loss**

1. **Distance:** Signal power decreases as distance increases.
2. **Reflection:** Signals reflect from buildings and other surfaces.
3. **Diffraction:** Signals bend around obstacles.
4. **Scattering:** Signals spread in different directions.
5. **Absorption:** Some signal energy is absorbed by walls, trees and other materials.

### **Types of Path Loss Models**

**A. Free Space Propagation Model**

- Assumes a clear Line of Sight (LOS) between transmitter and receiver.
- There are no obstacles in the signal path.
- Used to calculate received signal power.

Friis Transmission Equation:

\[ P_r=P_tG_tG_r\left(\frac{\lambda}{4\pi d}\right)^2 \]

Where:

- \\(P_r\\) = Received power.
- \\(P_t\\) = Transmitted power.
- \\(G_t\\) = Transmitting antenna gain.
- \\(G_r\\) = Receiving antenna gain.
- \\(\lambda\\) = Wavelength.
- \\(d\\) = Distance.

**B. Two-Ray Ground Reflection Model**

- Considers two paths between transmitter and receiver.
- First path is the direct path.
- Second path is the ground-reflected path.
- The two signals combine at the receiver.

Received Power (large-distance approximation):

\[ P_r=\frac{P_tG_tG_rh_t^2h_r^2}{d^4} \]

Where \(h_t\) and \(h_r\) are the heights of transmitting and receiving antennas.

**C. Log-Normal Shadowing Model**

- Considers the effect of large obstacles such as buildings, hills and trees.
- These obstacles weaken the received signal.
- Shadowing is commonly represented using a log-normal model.

\[ PL(d)=PL(d_0)+10n\log\_{10}\left(\frac{d}{d_0}\right)+X\_\sigma \]

Where:

- \(PL(d)\) = Path loss at distance \(d\).
- \(PL(d_0)\) = Path loss at reference distance.
- \(n\) = Path loss exponent.
- \(X\_\sigma\) = Shadowing component in dB.

## **2. Signal Coverage**

### **Definition**

Signal Coverage is the geographical area within which a wireless transmitter provides a usable signal to receiving devices.

For example, a mobile tower provides network coverage within a particular surrounding area.

### **Working of Signal Coverage**

1. A transmitter sends radio signals.
2. Signals travel through the surrounding environment.
3. Mobile devices receive these signals.
4. Signal strength decreases as distance increases.
5. Beyond a certain distance, the signal may become too weak for reliable communication.

### **Factors Affecting Signal Coverage**

1. **Transmission Power:** Higher transmission power can increase coverage.
2. **Antenna Height:** Higher antennas can improve coverage by reducing obstruction.
3. **Frequency:** Different frequencies have different propagation and penetration characteristics.
4. **Obstacles:** Buildings, trees and hills weaken signals.
5. **Distance:** Greater distance generally reduces signal strength.
6. **Interference:** Other wireless signals can reduce communication quality.

### **Coverage Area Formula**

For an ideal circular coverage area:

\(A\) = \(\pi\)\(r^2\)

Where:

- \(A\) = Coverage area.
- \(r\) = Coverage radius.

## **Conclusion**

Path Loss Modelling helps estimate the reduction in wireless signal power during transmission, while Signal Coverage determines the geographical area where usable communication is available. Both are important for wireless network planning and designing reliable mobile communication systems.

# **Q3. Explain the need of wireless system in contrast with conventional communication system.**

**Answer:**

## **1. Introduction**

A conventional communication system generally uses physical cables, such as copper wires and optical fibres, to transmit information.

A wireless communication system uses electromagnetic waves, such as radio waves and microwaves, to transmit information without physical cables.

Wireless systems are needed because conventional wired systems have limitations related to mobility, installation, flexibility and accessibility.

## **2. Need for Wireless Communication Systems**

### **1. Mobility**

- Wired communication requires a physical cable connection.
- Wireless communication allows users to communicate while moving.
- Users can access mobile networks from different locations.

**Example:** Making a phone call while travelling.

### **2. Easy Installation**

- Wired networks require cables to be installed.
- Wireless networks generally require less cabling.
- They can be installed more easily in many locations.

**Example:** Installing Wi-Fi in a college building.

### **3. Flexibility**

- In wired systems, moving a device may require changing its cable connection.
- Wireless systems allow devices to connect without fixed cable connections.
- Devices can be added or relocated more easily.

### **4. Remote Area Connectivity**

- Installing cables in mountains, forests and rural areas can be difficult and expensive.
- Wireless communication can provide connectivity to such locations.
- Satellite communication is also useful for remote areas.

### **5. Cost Reduction**

- Wireless networks can reduce the cost of extensive cable installation.
- They are useful in locations where laying cables is difficult.

### **6. Emergency Communication**

- During natural disasters, wired communication infrastructure may get damaged.
- Wireless systems can provide alternative communication facilities.
- They are useful for rescue and emergency operations.

### **7. Scalability**

- Wireless networks allow additional devices to connect without installing separate physical cables for every device.
- This makes network expansion easier.

## **3. Difference Between Wireless and Conventional Communication Systems**

| Basis               | Wireless Communication                  | Conventional Wired Communication                                           |
| ------------------- | --------------------------------------- | -------------------------------------------------------------------------- |
| Transmission medium | Radio waves and electromagnetic waves   | Copper cables and optical fibres                                           |
| Mobility            | Supports mobility                       | Generally limited by cable connection                                      |
| Installation        | Generally easier                        | Requires physical cable installation                                       |
| Flexibility         | More flexible                           | Less flexible                                                              |
| Remote connectivity | Useful in remote areas                  | Cable installation may be difficult                                        |
| Interference        | Can be affected by radio interference   | Generally less affected by radio interference                              |
| Security            | Requires protection of wireless signals | Physical access to network infrastructure is an important security concern |
| Maintenance         | No extensive user-device cabling        | Requires maintenance of physical cables                                    |

## **4. Applications of Wireless Communication**

1. Mobile phones and cellular networks.
2. Wi-Fi and Bluetooth.
3. Satellite communication.
4. Wireless healthcare monitoring.
5. GPS and navigation systems.
6. Smart homes and IoT devices.
7. Emergency and military communication.

## **Conclusion**

Wireless communication systems are needed because they provide mobility, flexibility, easy installation and connectivity in remote locations. Unlike conventional wired systems, they do not require physical cables for every communication link. Therefore, wireless communication plays an important role in modern communication systems.

# **Q4. Explain the radio propagation mechanism in mobile communication.**

**Answer:**

## **1. Introduction**

Radio propagation refers to the way radio waves travel from a transmitting antenna to a receiving antenna.

In mobile communication, radio signals travel through different environments containing buildings, trees, vehicles and other obstacles.

When radio waves encounter these obstacles, they undergo three major propagation mechanisms:

1. Reflection
2. Diffraction
3. Scattering

## **2. Reflection**

**Definition:** Reflection occurs when radio waves strike a large surface and bounce back or change their direction.

**Causes:**

- Buildings
- Walls
- Metal surfaces
- Ground

**Working:**

1. Radio waves travel towards a surface.
2. They strike the surface.
3. A portion of the signal is reflected.
4. The reflected signal may reach the receiver through another path.

**Example:** Mobile signals reflecting from the walls of buildings.
![alt text](image-2.png)

## **3. Diffraction**

**Definition:** Diffraction occurs when radio waves bend around the edges of obstacles and reach areas where direct signals are blocked.

**Working:**

1. Radio waves travel towards an obstacle.
2. The obstacle blocks the direct signal.
3. Radio waves bend around its edges.
4. Some signal energy reaches the receiver behind the obstacle.

**Example:** A mobile phone receiving signals while standing behind a building.
![alt text](image-1.png)

## **4. Scattering**

**Definition:** Scattering occurs when radio waves strike small objects or rough surfaces and spread in multiple directions.

**Causes:**

- Trees and leaves.
- Poles.
- Street signs.
- Rough building surfaces.

**Working:**

1. Radio waves travel towards small objects.
2. They interact with these objects.
3. Signal energy spreads in different directions.
4. Some scattered signals reach the receiver.

**Example:** Radio signals scattering due to trees and leaves in a mobile communication environment.
![alt text](image.png)

## **5. Comparison of Radio Propagation Mechanisms**

| Reflection                 | Diffraction                 | Scattering                          |
| -------------------------- | --------------------------- | ----------------------------------- |
| Waves bounce from surfaces | Waves bend around obstacles | Waves spread in multiple directions |
| Large surfaces             | Obstacle edges              | Small objects and rough surfaces    |
| Example: Building walls    | Example: Building corners   | Example: Trees and leaves           |

## **6. Importance in Mobile Communication**

1. Helps radio signals reach receivers even when direct paths are blocked.
2. Allows communication in urban and indoor environments.
3. Contributes to multipath propagation.
4. Affects received signal strength.
5. Can cause fading and interference.

## **Conclusion**

Reflection, diffraction and scattering are the three major radio propagation mechanisms in mobile communication. They describe how radio waves interact with surrounding objects and reach mobile receivers through different paths. These mechanisms are important because they affect signal strength, coverage and communication quality.

## **Quick PYQ Revision – Four Questions**

| Question                             | Most Important Points                                                 |
| ------------------------------------ | --------------------------------------------------------------------- |
| Q1. Generations of Wireless Networks | 1G to 5G, technologies and features                                   |
| Q2. Path Loss and Signal Coverage    | Path loss models, formulas and coverage factors                       |
| Q3. Need for Wireless Systems        | Mobility, flexibility, installation and comparison with wired systems |
| Q4. Radio Propagation Mechanisms     | Reflection, diffraction and scattering with diagrams                  |

**Exam tip:** For Q2, remember the Friis equation and Two-Ray model. For Q4, practise drawing the three propagation diagrams. These will make your answers clearer and more complete.


# **Module I – Previous Year Questions (PYQs)**

## **Q5. What do you mean by propagation modes and what are the main problems of signal propagation?**

### **1. Propagation Modes**

Propagation modes refer to the different ways in which electromagnetic waves travel from a transmitting antenna to a receiving antenna.

The three main propagation modes are:

[NASA's mini satellites to study factors causing signal distortion](https://images.openai.com/static-rsc-4/v_FNAZiVEItIOfJVFdj2-zXOF9NgobVvcPBxvo_XW1bnh-X-MMw779zBgnB7jV3_KF35eizUGDNzYXPPcXypi9T0e3zcqz-bZr0VbUawMIP_YjxPBprsR0fbjTlc4sAb9g2taD3UR0oSnNyddl4voNkQTwrZVLCXvMP0AwJhzJE?purpose=inline)

[theweek.in](https://www.theweek.in/news/sci-tech/2019/06/12/NASAs-mini-satellites-to-study-factors-causing-signal-distortion.html?utm_source=chatgpt.com)

**1. Ground Wave Propagation**

- Radio waves travel along the surface of the Earth.
- They can follow the Earth's curvature.
- Mainly used for low-frequency communication.
- Example: AM radio broadcasting.

**2. Sky Wave Propagation**

- Radio waves are transmitted towards the ionosphere and reflected or refracted back towards Earth.
- It allows communication over long distances beyond the horizon.
- Mainly used in shortwave radio communication.

**3. Line-of-Sight (LOS) or Space Wave Propagation**

- Radio waves travel directly from the transmitting antenna to the receiving antenna.
- It generally requires a clear path between antennas.
- Used in mobile communication, television broadcasting, and satellite communication.

### **2. Main Problems of Signal Propagation**

During wireless communication, signals face several problems:

1\. **Path Loss:** Signal strength decreases as the distance between transmitter and receiver increases.

2\. **Reflection:** Radio waves bounce back after hitting large surfaces such as buildings and walls.

3\. **Diffraction:** Radio waves bend around obstacles such as buildings and hills.

4\. **Scattering:** Radio waves spread in different directions after hitting small objects such as trees and streetlights.

5\. **Multipath Propagation:** Multiple copies of the same signal reach the receiver through different paths, causing interference.

6\. **Shadowing:** Buildings, hills, and other large obstacles block or weaken the signal.

7\. **Doppler Effect:** Movement of the mobile receiver or transmitter causes a change in the received signal frequency.

**Conclusion:** These problems cause signal fading, interference, reduced signal strength, and poor communication quality.

## **Q6. Explain what path loss gradient means. Give some typical values of path loss gradient in different environments.**

### **1. Path Loss Gradient**

Path loss gradient describes how quickly the signal strength decreases as the distance between the transmitter and receiver increases.

It is commonly represented by the **path loss exponent (n)**.

The general path loss model is:

\[ PL(d)=PL(d_0)+10n\log\_{10}\left(\frac{d}{d_0}\right) \]

Where:

- \(PL(d)\) = Path loss at distance \(d\).
- \(PL(d_0)\) = Path loss at reference distance \(d_0\).
- \(n\) = Path loss exponent or gradient.
- \(d\) = Distance between transmitter and receiver.

**Meaning of path loss exponent:**

- Higher value of \(n\) means signal strength decreases more rapidly.
- Lower value of \(n\) means signal strength decreases more slowly.

### **2. Typical Values in Different Environments**

| Environment            | Typical path loss exponent (n) |
| ---------------------- | ------------------------------ |
| Free space             | 2                              |
| Open area / Rural area | 2–3                            |
| Suburban area          | 2.5–3.5                        |
| Urban area             | 3–4                            |
| Indoor environment     | 3–5                            |

These are approximate typical ranges; actual values depend on frequency, buildings, obstacles, and measurement conditions.

### **3. Importance of Path Loss Gradient**

1. Helps in estimating signal strength at different distances.
2. Helps in determining the coverage area of a base station.
3. Useful in wireless network planning.
4. Helps in selecting the location and transmission power of antennas.

**Conclusion:** Path loss gradient is important for predicting how radio signals weaken in different environments and for designing reliable wireless networks.

## **Q7. Explain and compare different types of multiple access techniques.**

### **1. Multiple Access Techniques**

Multiple access techniques are methods that allow multiple users to share the same communication channel or available radio spectrum without causing excessive interference.

In wireless communication, multiple users need to communicate with a base station simultaneously. Multiple access techniques manage the available resources among them.

The main multiple access techniques are:

### **1. FDMA (Frequency Division Multiple Access)**

[PPT - Lecture 4: Medium Access Control PowerPoint Presentation, free download - ID:1690773](https://images.openai.com/static-rsc-4/BRWGlUaFMVCxSrRFvKEqXf2ISOWkv9T51ruxrr7YW8QZm5ex11ILoqH29fMUXM1bdx7p75-YuyvatS7-XL1D9mgUejdN-6x54NSWeTWLOrIfnEuBaUwJ3J3vStqiRCyKGDPw0satjQV_Bf7nVUOjj3XmU-T9-Dl_k2j0Qu5kUco?purpose=inline)

[slideserve.com](https://www.slideserve.com/ford/lecture-4-medium-access-control?utm_source=chatgpt.com)

- The total frequency band is divided into smaller frequency channels.
- Each user gets a separate frequency channel.
- Multiple users can communicate simultaneously using different frequencies.
- Guard bands are used to reduce interference between channels.
- Example: 1G analog cellular systems.

### **2. TDMA (Time Division Multiple Access)**

[PPT - CHAPTER 5 PowerPoint Presentation, free download - ID:543265](https://images.openai.com/static-rsc-4/nnWxvFI8b2BuH9uRfXi8G84wzDf9PlDufdIFUZkZlRjEJkuJOifAFGmG19jxXtRhVxsf6Wph9PwM5cL1rBZkTOGJ2i_gKqrUmbwHy95O_1livhYL16clizwZoGrUhRxaYQeqQPLi35bzlWv70AQeBXcIhqUPaX3bdsp9yUnwGP8?purpose=inline)

[slideserve.com](https://www.slideserve.com/elon/wireless-communications-powerpoint-ppt-presentation?utm_source=chatgpt.com)

- All users share the same frequency channel.
- Time is divided into small slots.
- Each user is assigned a separate time slot for communication.
- Users transmit one after another in their assigned slots.
- Example: GSM (2G) cellular systems.

### **3. CDMA (Code Division Multiple Access)**

[PPT - ECE 5221 Personal Communication Systems PowerPoint Presentation, free download - ID:6593821](https://images.openai.com/static-rsc-4/txWk6K6UacAeGwF0jRzkk4C4SD4DKt_gdGfS6HTa0pTsyw2ycWOaxF4CI1kJBN1yBiKQkqthgoRB1YZTnpMbXZq2_d-cBLYbw7GhmS3w-Gr80CJFVb4FUYbWNr7JOBtXl_6rr9Yi5x7vvB_xcf_snWID-zkgyJXoObWf63TpPAs?purpose=inline)

[slideserve.com](https://www.slideserve.com/carson-brady/ece-5221-personal-communication-systems?utm_source=chatgpt.com)

- All users share the same frequency band at the same time.
- Each user is assigned a unique code.
- The receiver uses the corresponding code to identify the required user's signal.
- It provides better resistance to interference and supports soft handoff.
- Example: IS-95 and CDMA2000.

### **4. OFDMA (Orthogonal Frequency Division Multiple Access)**

[How Radio Waves Carry Data | Telecom Unpacked](https://images.openai.com/static-rsc-4/oCEr84lNiKMwmOYS5vpLT8qWcNs61gCAmcGXVdTlspmltffpz3Pwo5R78Ieye7gBMkKUmBhCjdz1_OWQPYK5Qf2boIFyqHmhpLrlWf0NEjK4xcQGKov9A1XOj7g0H2A9MF5nrkPuMSnv1_xJLY1Od7SZy5BJ4Bz-ExyiurCkxmw?purpose=inline)

[telecomunpacked.com](https://www.telecomunpacked.com/post/how-radio-waves-carry-data?utm_source=chatgpt.com)

- The available bandwidth is divided into many small orthogonal subcarriers.
- Different groups of subcarriers are assigned to different users.
- Multiple users can transmit simultaneously.
- It provides efficient spectrum utilization and supports high data rates.
- Example: LTE and 5G NR.

### **5. Comparison of Multiple Access Techniques**

| Feature           | FDMA                  | TDMA                 | CDMA            | OFDMA                 |
| ----------------- | --------------------- | -------------------- | --------------- | --------------------- |
| Resource division | Frequency             | Time                 | Code            | Subcarriers           |
| User separation   | Different frequencies | Different time slots | Different codes | Different subcarriers |
| Transmission      | Simultaneous          | One by one in slots  | Simultaneous    | Simultaneous          |
| Synchronization   | Less critical         | Required             | Required        | Required              |
| Example           | 1G                    | GSM (2G)             | IS-95           | LTE, 5G               |

**Conclusion:** Multiple access techniques allow many users to share limited radio spectrum efficiently. FDMA divides frequency, TDMA divides time, CDMA divides codes, and OFDMA divides subcarriers.

## **Q8. Discuss the handoff phenomenon in detail.**

### **1. Introduction to Handoff**

Handoff, also known as handover, is the process of transferring an ongoing call or data session from one cell or base station to another without interrupting communication.

In a cellular network, the coverage area is divided into smaller regions called cells. Each cell is generally served by a base station.

When a mobile user moves from one cell to another, the network transfers the connection to the new base station. This process is called handoff.

[How Cell Towers Work: The Complete Technical Guide to Cellular Base Stations | The Telecom Stack](https://images.openai.com/static-rsc-4/g1QrlHE0WNQM1MnCAeMeqy9Mr7X24NARfjXHGfgAgDx1-cOJmcL0z8IvyyDnD5yILcuXShIsKFnFAlGyRy40E54WCjHN98juXHVGdNaX80GKIL50dx5niDfHyxnSpIq1_wdIHeFgbM1irwpMiAqC8mWC0uxuDIRE5EspVdaMmfg?purpose=inline)

[telecomunpacked.com](https://www.telecomunpacked.com/post/how-cell-towers-work?utm_source=chatgpt.com)

### **2. Need for Handoff**

Handoff is required because:

1. **User Mobility:** Users move from one cell to another while communicating.
2. **Weak Signal Strength:** The signal from the current base station becomes weak.
3. **Better Signal Quality:** Another base station may provide a stronger signal.
4. **Interference Reduction:** The network may transfer a user to reduce interference.
5. **Network Load Balancing:** Users may be shifted to another cell to reduce congestion.

### **3. Types of Handoff**

**1. Hard Handoff**

- Also called *break-before-make* handoff.
- The connection with the old base station is disconnected before establishing a connection with the new base station.
- There may be a very small interruption during the transfer.
- Commonly associated with GSM and other TDMA-based systems.

[Basic Handover Types in Mobile Network - IPLOOK](https://images.openai.com/static-rsc-4/lW_U91-JLCE0BsrRDVA93VM5s9t4I6hLA9RticNRNriEr2982A_-2m1ShiLwTsNae8pfZ-8MNa_DY7SZhN_ofE7YmeXbNbWaNkY93aQ1p--x93QRGrlViFGnThx6V2X6EQC-vLBI3_Euk-GrZ4zMWQTcWJ346ZRHXAvTTfgEp3w?purpose=inline)

[iplook.com](https://www.iplook.com/info/basic-handover-types-in-mobile-network-i00362i1.html?utm_source=chatgpt.com)

**2. Soft Handoff**

- Also called *make-before-break* handoff.
- The mobile device connects to the new base station before disconnecting from the old one.
- Both connections may remain active for a short period.
- It provides smoother communication with less interruption.
- Commonly used in CDMA systems.

[Handoff strategies in details](https://images.openai.com/static-rsc-4/5nBnZtGHxhiYdqlusDv3jvHJR515xKWVMHM9nDetegppm91kpcD761syVAoCh42DfWJu9MhS57QGCIwMeQ1N0XS4GpHcZDwEU6ULl2xOp_lNx9WipF6AP-iYzzuTThAemsljdt1WLa4JDYTk9ZvF9vX7I7QdLSssBsPiOf5s6oY?purpose=inline)

[ques10.com](https://www.ques10.com/p/20491/handoff-strategies-in-details-1/?utm_source=chatgpt.com)

### **4. Handoff Process**

The handoff process generally involves the following steps:

**Step 1: Signal Monitoring**

Mobile device continuously measures signal strength and quality from nearby base stations.

**Step 2: Handoff Decision**

Network checks whether the current signal is weak or another cell provides a better signal.

**Step 3: Resource Allocation**

The new base station allocates the required channel or radio resources.

**Step 4: Connection Transfer**

The communication connection is transferred to the new base station.

**Step 5: Old Connection Release**

The old connection is released after successful handoff.

### **5. Handoff Initiation Methods**

Handoff can also be classified according to who makes the handoff decision:

1. **Network-Controlled Handoff (NCHO):** The network measures signal quality and decides when to perform handoff.
2. **Mobile-Assisted Handoff (MAHO):** The mobile device measures signals from nearby base stations and reports them to the network. The network makes the final decision.
3. **Mobile-Controlled Handoff (MCHO):** The mobile device itself makes the handoff decision based on signal measurements.

### **6. Handoff Problems**

1. **Call Dropping:** An ongoing call may disconnect if handoff fails.
2. **Handoff Delay:** Delay may occur while switching between base stations.
3. **Ping-Pong Effect:** A mobile device may repeatedly switch between two cells due to fluctuating signal strength.
4. **Network Congestion:** The target cell may not have enough resources to accept the user.
5. **Interference:** Signals from nearby cells may affect communication quality.

### **7. Importance of Handoff**

- Maintains continuous communication while moving.
- Reduces call drops.
- Improves network performance.
- Provides better signal quality.
- Supports user mobility in cellular networks.

**Conclusion:** Handoff is an essential feature of cellular communication that maintains an ongoing call or data session while a user moves between different cells.

**Exam preparation tip:** Give special attention to the comparison of FDMA, TDMA, CDMA and OFDMA, the path loss exponent table, and the difference between hard and soft handoff. These are particularly suitable for comparison-based and descriptive questions.