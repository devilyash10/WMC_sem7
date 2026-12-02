# **Module II – Previous Year Questions (PYQs)**

## **Q1. Explain how handover takes place in GSM. What are the problems associated with handover in GSM?**

### **1. Introduction**

Handover (or handoff) in GSM is the process of transferring an ongoing call or data connection from one cell or Base Transceiver Station (BTS) to another without disconnecting the user.

GSM uses **hard handover**, which follows the *break-before-make* principle. The connection with the old BTS is released before the new connection is established.

### **2. How Handover Takes Place in GSM**

![alt text](image-5.png)

The handover process takes place in the following steps:

1\. **Signal Measurement:** The Mobile Station (MS) continuously measures the signal strength and quality of the serving BTS and nearby BTSs.

2\. **Measurement Report:** The MS sends measurement reports to its serving BTS. These reports contain information about signal strength and quality.

3\. **Handover Decision:** The Base Station Controller (BSC) analyses the measurement reports and decides whether handover is required. It considers signal strength, quality, interference and network conditions.

4\. **Channel Allocation:** The target BTS is selected, and a free radio channel is allocated for the mobile user.

5\. **Handover Command:** The network sends a handover command to the mobile station through the old BTS.

6\. **Switching:** The mobile station leaves the old channel and tunes to the new channel assigned by the target BTS.

7\. **Handover Completion:** The mobile station establishes communication with the new BTS and sends a handover completion message.

8\. **Old Channel Release:** After successful handover, the resources of the old BTS are released.

### **3. Problems Associated with Handover in GSM**

1\. **Call Dropping:** If handover fails, the ongoing call may get disconnected.

2\. **Handover Delay:** Time is required to select a new BTS, allocate a channel and establish a connection.

3\. **Channel Unavailability:** The target BTS may not have a free channel to accept the mobile user.

4\. **Ping-Pong Effect:** The mobile station may repeatedly switch between two BTSs due to fluctuating signal strength.

5\. **Interference:** Interference from neighbouring cells can affect signal quality and handover decisions.

6\. **Network Congestion:** Heavy traffic in the target cell may prevent successful handover.

**Conclusion:** GSM handover maintains communication while a user moves between cells. However, delay, interference, congestion and channel unavailability can cause handover failure or call dropping.

## **Q2. What is Signal-to-Interference Ratio (SIR)? Explain.**

### **1. Definition**

Signal-to-Interference Ratio (SIR) is the ratio of the received desired signal power to the total interference power from unwanted signals.

It indicates the quality of a received signal in a wireless communication system.

A higher SIR means better signal quality, whereas a lower SIR indicates greater interference.

### **2. Formula**

\[ SIR=\frac{\text{Desired Signal Power}}{\text{Interference Power}} \]

In decibels (dB):

\[ SIR(dB)=10\log\_{10}\left(\frac{S}{I}\right) \]

Where:

- \(S\) = Received desired signal power.
- \(I\) = Total interference power.

### **3. Explanation**
![alt text](image-4.png)

In a cellular network, multiple base stations operate using radio frequencies. Signals from other users or neighbouring cells may interfere with the desired signal.

For example:

- The mobile phone receives a desired signal from its serving BTS.
- It may also receive unwanted signals from neighbouring BTSs.
- These unwanted signals are called co-channel or adjacent-channel interference, depending on their source.
- SIR measures how strong the desired signal is compared with the interference.

### **4. Example**

Suppose:

- Desired signal power = 100 mW
- Interference power = 10 mW

Then,

\[ SIR=\frac{100}{10}=10 \]

In dB:

\[ SIR(dB)=10\log\_{10}(10) \]

\[ \boxed{SIR=10\ dB} \]

### **5. Importance of SIR**

1. It measures the quality of wireless communication.
2. It helps in reducing interference in cellular networks.
3. It is useful in frequency planning and cell design.
4. It affects voice quality and data transmission speed.
5. It helps determine the performance and capacity of a wireless network.

**Conclusion:** SIR is an important parameter for measuring wireless signal quality. A higher SIR generally results in more reliable communication and fewer transmission errors.

## **Q3. Explain GSM Architecture and Services.**

### **1. Introduction**

GSM (Global System for Mobile Communications) is a digital cellular communication standard developed for 2G mobile networks. It provides voice communication, SMS, and data services.

GSM architecture consists of different components that work together to provide communication between mobile users.

### **2. GSM Architecture**

GSM architecture is mainly divided into four major subsystems:

1. Mobile Station (MS)
2. Base Station Subsystem (BSS)
3. Network and Switching Subsystem (NSS)
4. Operation and Support Subsystem (OSS)


![alt text](image-7.png)
![alt text](image-8.png)

![alt text](image-3.png)

**1. Mobile Station (MS)**

The Mobile Station is the device used by the subscriber to communicate through the GSM network.

It consists of:

- **Mobile Equipment (ME):** The physical mobile phone or device.
- **SIM (Subscriber Identity Module):** Stores subscriber identity and authentication information.

**2. Base Station Subsystem (BSS)**

BSS manages radio communication between mobile stations and the network.

It contains:

- **BTS (Base Transceiver Station):** Communicates directly with mobile phones and transmits or receives radio signals.
- **BSC (Base Station Controller):** Controls multiple BTSs and manages radio resources, channel allocation and handover within its area.

**3. Network and Switching Subsystem (NSS)**

NSS manages call processing, switching, mobility management and subscriber information.

Its important components are:

- **MSC (Mobile Switching Centre):** Handles call setup, routing, switching and mobility management.
- **GMSC (Gateway MSC):** Connects the GSM network with external networks such as PSTN.
- **HLR (Home Location Register):** Stores permanent subscriber information and service details.
- **VLR (Visitor Location Register):** Temporarily stores information about subscribers currently present in an MSC area.
- **AuC (Authentication Centre):** Verifies subscriber identity and provides authentication information.
- **EIR (Equipment Identity Register):** Maintains information about mobile equipment identities and can help identify unauthorized or stolen devices.

**4. Operation and Support Subsystem (OSS)**

OSS is responsible for monitoring, managing and maintaining the GSM network.

Its functions include:

- Network monitoring.
- Fault detection.
- Configuration management.
- Performance management.

### **3. GSM Services**

GSM provides three main categories of services:

**1. Teleservices**

These services allow users to communicate directly.

Examples:

- Voice calls.
- Emergency calls.
- SMS (Short Message Service).
- Fax services (in supported GSM implementations).

**2. Bearer Services**

Bearer services provide the facility to transfer data between users or networks.

Examples:

- Circuit-switched data transmission.
- Data communication.
- Fax-related data transmission.

**3. Supplementary Services**

These services provide additional features along with basic communication services.

Examples:

- Call forwarding.
- Call waiting.
- Call barring.
- Caller identification.
- Conference calling.

### **4. Advantages of GSM**

1. Provides digital voice communication.
2. Supports international roaming.
3. Uses SIM cards for subscriber identification.
4. Supports SMS and data services.
5. Provides authentication and encryption mechanisms.

**Conclusion:** GSM architecture uses different subsystems to manage radio communication, switching, subscriber information and network operations. Its services include teleservices, bearer services and supplementary services.

## **Q4. Explain handoff techniques in a cellular network.**

### **1. Introduction**

Handoff (or handover) is the process of transferring an ongoing call or data session from one cell or base station to another when a mobile user moves or when the current connection becomes unsuitable.

It ensures continuous communication without disconnecting the user.

### **2. Types of Handoff Techniques**

Handoff techniques can be classified according to how the connection is transferred and how the handoff decision is made.

### **A. Based on Connection Transfer**

**1. Hard Handoff**

[PPT - Chapter 10 Mobile Communication Systems PowerPoint Presentation, free download - ID:1596502](https://images.openai.com/static-rsc-4/b5btd2IxAePKUHPGQbHZDi0nhhB1zT93yrvEmMwFQOKwTKJWd0okWlnQDh2LKGXgo1tkC0Q04yzBxDwVGhLuv0FNES65teuCUD-OHL4QrgRkMAivak_AF8SddHGvB8Wgd5UHsDGcHq6kzmf4S1Ol_0FceicyWO9FNhRS0Up5q3U?purpose=inline)

[slideserve.com](https://www.slideserve.com/nhu/chapter-10-mobile-communication-systems?utm_source=chatgpt.com)

- Also called *break-before-make* handoff.
- The connection with the old base station is disconnected before connecting to the new base station.
- Only one base station connection is maintained at a time.
- A small interruption may occur during the transfer.
- Used in GSM and many other cellular systems.

**2. Soft Handoff**

[PPT - Chapter 10 Mobile Communication Systems PowerPoint Presentation, free download - ID:1596502](https://images.openai.com/static-rsc-4/QuQef3ANpWkBbHIvg8D6RMJf21ivSYou4j31NEa2gB6N4aYxIJWzbTssDc6xkuaWG8J9lHaWnkBBuXxBUi2CN1tljuD0Rp3c8STh0O0Ehj01i-wl1BTGp2umChcY10_Xth5_FkCA91IrOHZKnplvEf5GMnOg2W9tTCkOcIzd5Dk?purpose=inline)

[slideserve.com](https://www.slideserve.com/nhu/chapter-10-mobile-communication-systems?utm_source=chatgpt.com)

- Also called *make-before-break* handoff.
- The mobile station connects to the new base station before disconnecting from the old one.
- Both base stations may communicate with the mobile station simultaneously for a short period.
- It reduces the chance of call interruption.
- Commonly used in CDMA systems.

### **B. Based on Handoff Decision**

**1. Network-Controlled Handoff (NCHO)**

- The network measures the signal strength and quality.
- The network decides when and where handoff should take place.
- The mobile station does not make the final decision.

**2. Mobile-Assisted Handoff (MAHO)**

- The mobile station measures signal strength and quality from nearby base stations.
- It sends measurement reports to the network.
- The network makes the final handoff decision.
- Used in GSM.

**3. Mobile-Controlled Handoff (MCHO)**

- The mobile station measures signals from nearby base stations.
- It decides when to perform handoff.
- It selects a suitable target base station based on signal conditions.

### **3. Comparison of Handoff Techniques**

| Feature      | Hard Handoff               | Soft Handoff                                     |
| ------------ | -------------------------- | ------------------------------------------------ |
| Principle    | Break-before-make          | Make-before-break                                |
| Connection   | One base station at a time | Temporary connection with multiple base stations |
| Interruption | Possible                   | Usually very low                                 |
| Complexity   | Comparatively simple       | More complex                                     |
| Example      | GSM                        | CDMA                                             |

| Decision technique | Decision maker                   |
| ------------------ | -------------------------------- |
| NCHO               | Network                          |
| MAHO               | Mobile measures; network decides |
| MCHO               | Mobile station                   |

### **4. Handoff Process**

The general handoff process involves:

1. **Measurement:** The mobile station or network measures signal strength and quality.
2. **Decision:** The system decides whether handoff is required.
3. **Target Selection:** A suitable neighbouring base station is selected.
4. **Resource Allocation:** The target base station allocates a channel or radio resources.
5. **Connection Transfer:** The mobile station switches to the new base station.
6. **Completion:** The old connection is released after successful transfer.

### **5. Problems During Handoff**

- Call dropping due to handoff failure.
- Delay during connection transfer.
- Unavailability of free channels in the target cell.
- Ping-pong effect due to fluctuating signal strength.
- Interference from neighbouring cells.

**Conclusion:** Handoff techniques maintain continuous communication in cellular networks. Hard and soft handoffs describe how connections are transferred, while NCHO, MAHO and MCHO describe how handoff decisions are made.

**Important exam note:** Remember these distinctions clearly:

- GSM uses **hard handoff**.
- GSM uses **Mobile-Assisted Handoff (MAHO)** for handoff measurements and decisions.
- GSM architecture has four major subsystems: MS, BSS, NSS and OSS.
- GSM services are classified into teleservices, bearer services and supplementary services.


# **Module II – Previous Year Questions (PYQs)**

## **Q5. Explain the concept of frequency reuse in a cellular radio system and how does it work?**

### **1. Introduction**

Frequency reuse is a technique used in cellular communication systems in which the same frequency channels are reused in different cells that are sufficiently separated from each other.

It helps in making efficient use of the limited available radio spectrum and increases the capacity of the cellular network.

### **2. Concept of Frequency Reuse**

In a cellular system, the entire geographical area is divided into small regions called **cells**. Each cell is served by a base station.

- A group of neighbouring cells is assigned different frequency channels.
- This group is called a **cluster**.
- After a certain distance, the same frequency channels can be reused in another cell.
- The cells using the same frequency are called **co-channel cells**.

[PPT - Chapter 5 PowerPoint Presentation, free download - ID:1548268](https://images.openai.com/static-rsc-4/NcFxDqw0ppPDk2-L_3rToBLUKGVvAsUdbU2jA9mA5ceM8m-EwnhpB3Y-N255XuYdGnursx3h2Vd3t1cwf8nes7dSgRPk7blvRnYe07TIixNkIESCxlydWZwVjaZusvyKnbSWRrTA0Wo9NtmhMAQxwLJ3jg9LUDfIzqDq0FLhEy8?purpose=inline)

[slideserve.com](https://www.slideserve.com/micah/chapter-5-powerpoint-ppt-presentation?utm_source=chatgpt.com)

### **3. How Frequency Reuse Works**

Frequency reuse works in the following steps:

1\. **Division into Cells:** The entire coverage area is divided into small hexagonal cells, each having a base station.

2\. **Frequency Assignment:** Different frequency channels are assigned to neighbouring cells to avoid interference.

3\. **Cluster Formation:** A group of cells using different frequency sets is called a cluster.

4\. **Reuse of Frequencies:** The same frequency set is assigned to another cluster located sufficiently far away from the first cluster.

5\. **Interference Management:** A sufficient distance is maintained between co-channel cells to reduce co-channel interference.

### **4. Frequency Reuse Factor**

The frequency reuse factor indicates the fraction of the total available channels assigned to each cell.

\[ \text{Reuse Factor}=\frac{1}{N} \]

Where \(N\) is the number of cells in a cluster.

For example, if a cluster contains 7 cells:

\[ \text{Reuse Factor}=\frac{1}{7} \]

Each cell receives approximately one-seventh of the total available channels.

### **5. Cluster Size and Reuse Distance**

For a regular hexagonal cellular system, the cluster size is:

\[ N=i^2+ij+j^2 \]

Where:

\- \(i,j\) are non-negative integers that determine the cluster pattern.

The frequency reuse distance is:

\[ D=R\sqrt{3N} \]

Where:

- \(D\) = Distance between nearest co-channel cell centres.
- \(R\) = Radius of a cell.
- \(N\) = Cluster size.

### **6. Advantages of Frequency Reuse**

1. Efficient utilization of limited radio spectrum.
2. Increases the capacity of cellular networks.
3. Allows a large number of users to communicate.
4. Reduces the need for additional frequency allocation.
5. Supports expansion of cellular networks.

**Conclusion:** Frequency reuse is an important technique in cellular communication that allows the same frequency channels to be used in different cells while maintaining sufficient separation to control interference.

## **Q6. Explain the significance of sectoring in reducing co-channel interference.**

### **1. Introduction**

Sectoring is a technique used in cellular networks to reduce co-channel interference by dividing a cell into smaller sectors using directional antennas.

Instead of using one omnidirectional antenna to cover the entire cell, multiple directional antennas are used to cover different parts of the cell.

### **2. Concept of Sectoring**

In a normal cellular system, an omnidirectional antenna transmits and receives signals in all directions. This may cause interference from co-channel cells.

In sectoring, the cell is divided into sectors, and each sector is served by a directional antenna.

The two common types are:

**1. 120-degree Sectoring (Three-Sector Cell)**

- The cell is divided into three sectors.
- Each sector covers approximately 120 degrees.
- Three directional antennas are used.

[공부 | 무선 통신 - 12 | 블로그](https://images.openai.com/static-rsc-4/u5vhHV7a8mo5U2hdYV0VAQAgy1WKgqqaCZPwP_hYrk1QIksitypT3VNhW4dZMxLZql3sXmyYM8piEkEL3D4IW2EU4y9SeEV3fUyMScuXyuY_u9wOSL2-UZj3omy2uYHUYLuy0vLwuq94k2Nkv-_7QMhF5WjFKH2trJSXGgTn_jk?purpose=inline)

[hve4638.github.io](https://hve4638.github.io/posts/wireless-communication-note12/?utm_source=chatgpt.com)

**2. 60-degree Sectoring (Six-Sector Cell)**

- The cell is divided into six sectors.
- Each sector covers approximately 60 degrees.
- Six directional antennas are used.

[Improving Coverage and Capacity in Cellular System - Engineeringa2z](https://images.openai.com/static-rsc-4/-mZUhhqrLTQbEfk764FOEK46IttFJPK-FzNNvuJZaur-Ncaw7zyKo2rd9p4xqisbPfB5EAr-RvKAJU_4MpZkQXmkxFfFXifjPeDjn8yoscAR94Vgixy77yC9FEsUZcrCkznXmgtmX8Ry5qXdipGk3Qd-aD0-9-JgOKkA6dVbA7o?purpose=inline)

[engineeringa2z.com](https://www.engineeringa2z.com/improving-capacity-in-cellular-system/?utm_source=chatgpt.com)

### **3. How Sectoring Reduces Co-channel Interference**

1\. **Directional Transmission:** Directional antennas transmit signals mainly in a specific direction rather than in all directions.

2\. **Reduced Interference:** Signals from co-channel cells are less likely to enter the receiving sector because of antenna directionality.

3\. **Improved Signal Quality:** The desired signal becomes stronger relative to unwanted interfering signals.

4\. **Better SIR:** Sectoring improves the Signal-to-Interference Ratio (SIR).

5\. **Improved Communication:** Reduced interference helps improve voice quality and data transmission reliability.

### **4. Significance / Advantages of Sectoring**

- Reduces co-channel interference.
- Improves signal quality.
- Increases the SIR.
- Allows better frequency reuse.
- Improves the overall performance of cellular networks.

### **5. Limitations of Sectoring**

- Requires more directional antennas.
- Increases installation and maintenance complexity.
- Requires careful frequency and channel assignment.
- May increase handoff requirements when users move between sectors of the same cell.

**Conclusion:** Sectoring reduces co-channel interference by using directional antennas to limit the transmission and reception of signals to specific regions. It improves SIR and overall cellular network performance.

## **Q7. Explain how handover takes place in GSM. What are the problems associated with handover in GSM?**

Already answered

This is a **repeated question**. Refer to:

\- **Module II – Q1:** "Explain how handover takes place in GSM. What are the problems associated with handover in GSM?"

It was answered in my earlier response, immediately before the GSM Architecture and Services question. You can use that answer directly; no need to prepare it again.


# **Module II – Previous Year Questions (PYQs)**

## **Q8. Define the following terms of a cellular mobile system.**

### **1. Cellular Area**

A cellular area is a geographical region divided into smaller regions called **cells** to provide wireless communication services.

Each cell is generally served by a base station that communicates with mobile users within its coverage area.

### **2. Reuse Distance**

Reuse distance is the minimum distance between the centres of two nearest cells that use the same frequency channels.

It is represented by \(D\).

For a hexagonal cellular system:

\[ D=R\sqrt{3N} \]

Where:

- \(R\) = Radius of a cell.
- \(N\) = Cluster size.

### **3. Reuse Frequency**

Reuse frequency refers to the use of the same frequency channels repeatedly in different cells of a cellular network, provided that sufficient distance is maintained between those cells to control interference.

It helps in efficient utilization of the available radio spectrum.

### **4. Co-channel Interference**

Co-channel interference occurs when two or more cells use the same frequency channels and their signals interfere with each other.

- It occurs between cells using identical frequencies.
- It can be reduced by increasing the reuse distance.
- Proper frequency planning helps control it.

### **5. Adjacent Channel Interference**

Adjacent channel interference occurs when signals from nearby frequency channels interfere with each other.

It generally happens due to imperfect filtering, insufficient channel separation or strong signals from neighbouring channels.

**It can be reduced by:**

- Using proper channel separation.
- Improving transmitter and receiver filters.
- Applying careful frequency assignment.

### **Difference Between Co-channel and Adjacent Channel Interference**

| Co-channel interference                        | Adjacent channel interference                                      |
| ---------------------------------------------- | ------------------------------------------------------------------ |
| Occurs between cells using the same frequency. | Occurs between nearby frequency channels.                          |
| Caused by frequency reuse.                     | Caused by imperfect filtering and insufficient channel separation. |
| Reduced by increasing reuse distance.          | Reduced by better filtering and channel separation.                |

## **Q9. Explain the long-distance interference over water path and over land path.**

Long-distance radio propagation refers to the transmission of radio signals over large distances. The propagation characteristics differ over water and land because their surfaces have different electrical and physical properties.

### **1. Long-Distance Propagation over Water Path**

[Wireless Channel Models for Over-the-Sea Communication: A Comparative Study | MDPI](https://images.openai.com/static-rsc-4/e2z9-S6NrnUQxqPWc2seQBxI1jzjRxZBwmZ3jUifjyoa6_uEui_UPbgra_TZi9r-l7AztSkGNHSNkQ1TpCb02AzEkCrDEy-xmpek4QK3Sx9cos77u-n_cAeLGHx7RHWtmIvxRIIHTA4bZZ2LPF5A9YK8aUoBst5ZdiBWD2Aqgqs?purpose=inline)

[mdpi.com](https://www.mdpi.com/2076-3417/9/3/443?utm_source=chatgpt.com)

- Water surfaces are generally smooth compared to land surfaces.
- Radio waves can undergo strong reflection from the water surface.
- The direct and reflected waves may combine constructively or destructively.
- This can produce signal enhancement or fading at the receiver.
- Water can support relatively strong surface-wave propagation at suitable lower frequencies.

**Main effect:** Strong reflections from the water surface can cause multipath interference and variations in received signal strength.

### **2. Long-Distance Propagation over Land Path**

[Why Antenna Specs Don't Tell the Whole RF Story - CEL](https://images.openai.com/static-rsc-4/0LaZoNiF97hPKlbZ8JUtPRrQdiAyl00HxI-DieezxYo9XNzjFGSPVbg8KGc5n1iIJY6V6CIf1AkprNOS0A5bMIJKcCepPHeRJtzhhU0ypcolTMRH7Cmc680Gjt22aEUZOH9dsRlv62ip7mPd448UUcLZUij8dYK7H1BYUYXG1s8?purpose=inline)

[cel.com](https://www.cel.com/blog/rf-throughput-vs-antenna-specs/?utm_source=chatgpt.com)

- Land surfaces are generally irregular due to hills, buildings, trees and other obstacles.
- Radio waves undergo reflection, diffraction and scattering.
- Obstacles may block signals and cause shadowing.
- The received signal may become weaker due to path loss.
- Multipath propagation can cause fading at the receiver.

**Main effect:** Irregular terrain and obstacles cause signal attenuation, shadowing, multipath fading and variations in received signal strength.

### **3. Comparison Between Water and Land Propagation**

| Water path                                                         | Land path                                             |
| ------------------------------------------------------------------ | ----------------------------------------------------- |
| Surface is generally smoother.                                     | Surface is generally irregular.                       |
| Strong surface reflection may occur.                               | Reflection, diffraction and scattering occur.         |
| Fewer terrain obstacles.                                           | Buildings, trees and hills create obstacles.          |
| Multipath may occur due to water reflection.                       | Multipath occurs due to multiple surrounding objects. |
| Surface-wave propagation can be important at suitable frequencies. | Obstruction and terrain effects are often important.  |

**Conclusion:** Radio propagation over water is strongly influenced by surface reflection, whereas propagation over land is affected by terrain, buildings, vegetation, diffraction and scattering.

## **Q9 (Numerical). In free-space propagation model, define antenna gain and received power. Find the far-field distance of an antenna with maximum dimension of 2 metres and operating frequency of 1000 MHz. Assume speed of light,&#x20;**\(c=3\times10^8\)**&#x20;m/s.**

### **1. Antenna Gain**

Antenna gain is the measure of how effectively an antenna directs radio-frequency energy in a particular direction compared with an ideal isotropic antenna.

It is represented by \(G\).

- Higher antenna gain means more energy is concentrated in a particular direction.
- It is generally expressed in dBi (decibels relative to an isotropic antenna).

### **2. Received Power**

Received power is the amount of radio-frequency power received by the receiving antenna after the signal travels through free space.

According to the Friis free-space propagation equation:

\[ P_r=P_tG_tG_r\left(\frac{\lambda}{4\pi d}\right)^2 \]

Where:

- \(P_r\) = Received power.
- \(P_t\) = Transmitted power.
- \(G_t\) = Gain of transmitting antenna.
- \(G_r\) = Gain of receiving antenna.
- \(\lambda\) = Wavelength.
- \(d\) = Distance between antennas.

### **3. Calculation of Far-Field Distance**

**Given:**

- Maximum antenna dimension, \(D=2\) m
- Operating frequency, \(f=1000\) MHz
- Speed of light, \(c=3\times10^8\) m/s

**Step 1: Convert frequency into Hz**

\[ f=1000\times10^6 \]

\[ f=10^9\text{ Hz} \]

**Step 2: Calculate wavelength**

We know:

\[ \lambda=\frac{c}{f} \]

Substituting the values:

\[ \lambda=\frac{3\times10^8}{10^9} \]

\[ \boxed{\lambda=0.3\text{ m}} \]

**Step 3: Calculate far-field distance**

The far-field distance is calculated using:

\[ R_f=\frac{2D^2}{\lambda} \]

Substituting the values:

\[ R_f=\frac{2\times(2)^2}{0.3} \]

\[ R_f=\frac{8}{0.3} \]

\[ \boxed{R_f=26.67\text{ metres}} \]

Final Answer: 26.67 metres

**Conclusion:** The far-field region begins approximately 26.67 metres from the antenna. Beyond this distance, the electromagnetic field can generally be treated as a far-field radiation pattern.

*Exam tip:* Remember the two important formulas for this numerical:

\[ \lambda=\frac{c}{f} \qquad R_f=\frac{2D^2}{\lambda} \]