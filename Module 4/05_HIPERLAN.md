## 📌 1. Introduction to HIPERLAN

> **Definition:** **HIPERLAN** stands for **HI**gh **PER**formance **R**adio **L**ocal **A**rea **N**etwork. It is a family of high-speed Wireless LAN standards developed by **ETSI** (European Telecommunications Standards Institute) as Europe's counterpart to **IEEE 802.11 (Wi-Fi)**.

### Key Highlights

* **Frequency Band:** Operates primarily in the **5 GHz** unlicensed band (less crowded than 2.4 GHz).
* **Main Purpose:** Designed to deliver **high-speed multimedia** (voice, video, data) with built-in **QoS (Quality of Service)** and seamless integration with wired networks like Ethernet, IP, and ATM.
* **Key Focus in Exams:** Out of the four versions, **HIPERLAN/1** and **HIPERLAN/2** are the most important for RGPV.

---

## 🗂️ 2. The HIPERLAN Family (4 Standards)

| Version | Also Known As | Speed | Range | Primary Use |
| --- | --- | --- | --- | --- |
| **HIPERLAN/1** | Wireless LAN | Up to **23.5 Mbps** | ~50 m | Ad-hoc & multi-hop WLAN (connectionless) |
| **HIPERLAN/2** | Wireless ATM / Broadband WLAN | Up to **54 Mbps** | ~30–150 m | High-speed infrastructure WLAN with strong **QoS** |
| **HIPERLAN/3** | HIPERACCESS | Up to **25 Mbps** | Up to **5 km** | Fixed wireless broadband (Point-to-Multipoint) |
| **HIPERLAN/4** | HIPERLINK | Up to **155 Mbps** | ~150 m (17 GHz) | Short-range, ultra-fast Point-to-Point backbone link |

---

## 🏗️ 3. HIPERLAN/1 vs. HIPERLAN/2 (Core Architecture)

### A. HIPERLAN/1 (Ad-Hoc & Multi-Hop WLAN)

* **Connectionless:** Works without a central Access Point (supports **Ad-Hoc** networking).
* **Multi-Hop Forwarding:** If Device A cannot directly reach Device C, Device B in the middle automatically forwards the packet.
* **Channel Access (EY-NPMA):** Uses **EY-NPMA** *(Elimination Yield – Non-Preemptive Priority Multiple Access)* instead of CSMA/CA to avoid collisions and give priority to urgent packets.

#### How EY-NPMA Works (3-Phase Flow — Draw in Exam)

```text
[ Phase 1: PRIORITIZATION ]
  -> Devices announce their packet priority (0 = highest, 4 = lowest).
  -> Lower-priority devices step back; only highest-priority devices continue.
               |
               v
[ Phase 2: CONTENTION (Elimination + Yield) ]
  -> Elimination: Remaining devices send a random-length burst; 
     the longest burst survives, others drop out.
  -> Yield: Survivors listen for a random time; the first one to 
     find the channel silent wins!
               |
               v
[ Phase 3: TRANSMISSION ]
  -> The single winning device safely transmits its data frame.

```

---

### B. HIPERLAN/2 (High-Speed QoS WLAN — Most Popular)

* **Connection-Oriented:** Devices must establish a logical connection with an **Access Point (AP)** before sending data (similar to Wireless ATM).
* **Physical Layer:** Uses **OFDM** (Orthogonal Frequency Division Multiplexing) at **5 GHz** to reach up to **54 Mbps** (very similar to IEEE 802.11a).
* **Centralized MAC:** Uses **Dynamic TDMA/TDD** controlled by the Access Point—guaranteeing lag-free **QoS** for live voice and video.
* **Two Modes:**
* **Centralized Mode:** Devices talk through an Access Point (normal Wi-Fi style).
* **Direct Mode:** Devices talk directly to each other (still managed by an AP).



#### HIPERLAN/2 Protocol Stack (Draw in Exam)

```text
+-------------------------------------------------------+
|   Upper Networks (Ethernet / IP / ATM / IEEE 1394)    |
+-------------------------------------------------------+
|   Convergence Layer (CL)                              | <-- Adapts upper networks
|   (Converts Ethernet/IP/ATM packets to fixed format)  |     to HIPERLAN/2
+-------------------------------------------------------+
|   Data Link Control (DLC) Layer                       | <-- MAC (TDMA/TDD),
|   (Error Control + MAC + Radio Link Control)          |     ARQ & QoS control
+-------------------------------------------------------+
|   Physical Layer (PHY)                                | <-- 5 GHz OFDM,
|   (Modulation, Coding & Radio Transmission)           |     up to 54 Mbps
+-------------------------------------------------------+

```

### Quick Comparison: HIPERLAN/1 vs. HIPERLAN/2

| Feature | HIPERLAN/1 | HIPERLAN/2 |
| --- | --- | --- |
| **Connection Type** | Connectionless | Connection-oriented |
| **Max Data Rate** | ~23.5 Mbps | Up to 54 Mbps |
| **Modulation** | GMSK | OFDM (BPSK, QPSK, 16/64-QAM) |
| **MAC Protocol** | EY-NPMA (Decentralized) | Dynamic TDMA/TDD (Centralized by AP) |
| **Topology** | Ad-hoc (supports Multi-hop) | Infrastructure (Centralized & Direct mode) |
| **QoS Support** | Basic (Priority-based) | Strong & Guaranteed (per connection) |

---

## ⚖️ 4. Advantages, Disadvantages & Limitations

### Advantages

* **Strong QoS (HIPERLAN/2):** Centralized TDMA scheduling makes it excellent for real-time audio, video, and multimedia.
* **Network Flexibility (Convergence Layer):** Easily connects to Ethernet, IP, ATM, or 3G cellular core networks.
* **Built-in Security:** Supports strong authentication and encryption (DES / 3DES) right out of the box.
* **Automatic Frequency Selection (DFS):** Access Points automatically pick the cleanest, interference-free 5 GHz channel.
* **Battery Saving:** Built-in sleep/power-saving modes extend mobile device battery life.

### Disadvantages

* **High Complexity:** Implementing centralized TDMA, Convergence Layers, and EY-NPMA made hardware more complex than Wi-Fi.
* **Higher Cost:** Equipment was more expensive to manufacture compared to mass-produced IEEE 802.11 devices.
* **Late to Market:** Arrived later than IEEE 802.11, which had already captured the global market.

### Limitations

* **Shorter Range:** Operating in the 5 GHz band means weaker wall penetration compared to 2.4 GHz networks.
* **Commercial Failure (Obsolete):** Despite being technically superior to early Wi-Fi in QoS, **IEEE 802.11 (Wi-Fi)** won the global market due to lower cost and wider vendor support.

---

## 🧠 5. Memory Tricks & Important Exam Questions

### Mnemonics

**1. To remember HIPERLAN/1 EY-NPMA Phases (`P → E → Y → T`):**

> **"Please Eat Your Toast"**
> * **P**rioritization
> * **E**limination
> * **Y**ield
> * **T**ransmission
> 
> 

**2. To remember HIPERLAN/2 Protocol Stack (`CL, DLC, PHY`):**

> **"Cool Data Packets"**
> * **C**onvergence Layer (CL)
> * **D**ata Link Control (DLC)
> * **P**hysical Layer (PHY)
> 
> 

### Important RGPV Exam Questions

1. What is HIPERLAN? Explain the HIPERLAN family (1, 2, 3, 4) and compare HIPERLAN/1 with HIPERLAN/2. *(10–14 Marks)*
2. Draw and explain the protocol architecture of HIPERLAN/2 (CL, DLC, and PHY layers). *(10 Marks)*
3. Explain the EY-NPMA channel access mechanism used in HIPERLAN/1 with a neat flow diagram. *(7–10 Marks)*
4. Compare HIPERLAN/2 with IEEE 802.11 (Wi-Fi). Why did Wi-Fi succeed commercially over HIPERLAN? *(7 Marks)*

---

## 📝 6. Short Summary (Simple English)

* **HIPERLAN** is a European high-speed WLAN standard created by **ETSI**, operating mainly at **5 GHz**.
* **HIPERLAN/1** is connectionless, supports ad-hoc multi-hop routing (23.5 Mbps), and uses **EY-NPMA** (Prioritization → Elimination → Yield → Transmission) for channel access.
* **HIPERLAN/2** is connection-oriented, reaches **54 Mbps** using **OFDM**, uses centralized **TDMA/TDD** for guaranteed **QoS**, and has a 3-layer stack (**Convergence Layer, DLC, PHY**).
* **Pros:** Strong QoS, strong security, works with IP/Ethernet/ATM. **Cons:** Complex, expensive, and commercially defeated by IEEE 802.11 (Wi-Fi).

---

## 📝 7. Full Summary (Hinglish)

* **HIPERLAN kya hai?**
HIPERLAN ka full form hai **High Performance Radio LAN**. Jaise America (IEEE) ne **Wi-Fi (802.11)** banaya, waise hi Europe ki agency **ETSI** ne **5 GHz** par chalne wala apna high-speed wireless standard banaya—jise HIPERLAN bolte hain.
* **HIPERLAN ke 4 Types:**
* **HIPERLAN/1:** Normal Ad-hoc WLAN (23.5 Mbps).
* **HIPERLAN/2:** High-speed QoS wala WLAN (54 Mbps) — *sabse famous*.
* **HIPERLAN/3 (HIPERACCESS):** 5 km door tak fixed wireless broadband (25 Mbps).
* **HIPERLAN/4 (HIPERLINK):** Bahut fast (155 Mbps) short-range point-to-point link.


* **HIPERLAN/1 kaise kaam karta hai?**
Yeh **connectionless** aur **Ad-hoc** hai (bina router ke chalta hai aur multi-hop forwarding karta hai). Isme collision rokne ke liye **EY-NPMA** protocol chalta hai (`Please Eat Your Toast`):
1. **Prioritization:** Sabse urgent packet wale devices aage aate hain.
2. **Elimination:** Devices random burst bhejte hain; sabse lamba burst wala bachta hai.
3. **Yield:** Bache hue devices thoda wait karte hain; jo pehle khali channel pakad le, wo jeet jata hai.
4. **Transmission:** Jeetne wala device apna data bhej deta hai.


* **HIPERLAN/2 kaise kaam karta hai?**
Yeh **connection-oriented** hai aur **OFDM** use karke **54 Mbps** speed deta hai. Isme Access Point **Dynamic TDMA/TDD** se sabko fixed time slots deta hai, isliye video aur voice bina lag ke (**strong QoS**) chalte hain.
Iske **3 Layers** hote hain (`Cool Data Packets`):
1. **Convergence Layer (CL):** Upar se aane wale Ethernet, IP, ya ATM packets ko HIPERLAN format mein badalta hai.
2. **DLC Layer:** Error fix (ARQ), MAC scheduling, aur QoS handle karta hai.
3. **PHY Layer:** 5 GHz par OFDM radio signals bhejta hai.


* **Fayde aur Nuksan:**
* **Fayde:** Zabardast QoS, strong security, aur IP/ATM/Ethernet sabke saath easily jud jata hai.
* **Nuksan & Limitations:** Banane mein complex aur mehnga tha, aur market mein late aaya. Isliye technically accha hone ke baad bhi saste aur popular **Wi-Fi (IEEE 802.11)** ne ise market se bahar kar diya.



---

🎉 **Boom! Module 4 is 100% COMPLETE!** 

**Quick Check-in:** Agar viva ya 2-mark question mein pucha jaye—*HIPERLAN/1 aur HIPERLAN/2 mein ek sabse bada structural difference kya hai?* (Hint: Connectionless vs. Connection-oriented!).
