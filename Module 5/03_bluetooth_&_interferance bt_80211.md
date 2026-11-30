# **Module V – Topic 3: Bluetooth Technology**

## **Part A: Bluetooth Technology**

### **1. Introduction**

**Bluetooth** is a short-range wireless communication technology used to exchange data between electronic devices without using cables.

It is commonly used to connect smartphones, laptops, headphones, speakers, keyboards and smartwatches.

Bluetooth is designed for low-cost, low-power and short-distance communication.




**Examples:**

- Connecting wireless earbuds to a mobile phone.
- Sharing files between nearby devices.
- Connecting a wireless keyboard to a laptop.
- Connecting a smartwatch to a smartphone.

### **2. Characteristics of Bluetooth**

1\. **Short-range communication:** Bluetooth is designed for communication over short distances. Its actual range depends on device power and environment.

2\. **Frequency band:** It operates in the 2.4 GHz ISM band.

3\. **Low power consumption:** It consumes relatively less power, making it suitable for battery-operated devices.

4\. **Wireless connectivity:** It eliminates the need for physical cables.

5\. **Low cost:** Bluetooth hardware is generally inexpensive.

6\. **Frequency hopping:** It changes its operating frequency to reduce the effect of interference.

7\. **Security:** It supports authentication and encryption to protect communication.

### **3. Working of Bluetooth**

Bluetooth communication generally works through the following steps:

1\. **Device Discovery:** A Bluetooth device searches for nearby Bluetooth-enabled devices.

2\. **Pairing:** The two devices establish a trusted relationship.

3\. **Connection Establishment:** A wireless connection is established between the devices.

4\. **Data Transmission:** Devices exchange information using radio waves.

5\. **Disconnection:** The connection is terminated when communication is completed or a device moves out of range.

![alt text](image.png)

### **4. Bluetooth Architecture**

Bluetooth uses two important network structures:

**A. Piconet**

A piconet is a small Bluetooth network consisting of one central device and multiple peripheral devices.

- One device acts as the Central (traditionally called Master).
- Other devices act as Peripherals (traditionally called Slaves).
- Devices synchronize with the Central's clock and frequency-hopping pattern.
- In classic Bluetooth BR/EDR, a piconet can have up to seven active peripherals.

![alt text](image-1.png)

**Example:** A laptop connected to a Bluetooth mouse, keyboard and headphones.

**B. Scatternet**

A scatternet is formed when two or more Bluetooth piconets are interconnected through a common device.

- A device participates in multiple piconets.
- It helps connect different Bluetooth networks.
- It can extend communication between groups of devices.

![alt text](image-2.png)

### **5. Bluetooth Technology and Frequency Hopping**

Bluetooth uses a technique called **Frequency Hopping Spread Spectrum (FHSS)**.

In this technique:

- The available frequency band is divided into multiple channels.
- Bluetooth rapidly changes its operating frequency.
- The transmitter and receiver follow the same hopping sequence.
- This helps reduce the effect of interference.

Classic Bluetooth BR/EDR uses 79 channels, each separated by 1 MHz, in the 2.4 GHz band.&#x20;



### **6. Advantages of Bluetooth**

1. Easy to use and install.
2. Low power consumption.
3. No physical cables required.
4. Low implementation cost.
5. Supports different types of devices.
6. Suitable for portable devices.

### **7. Disadvantages of Bluetooth**

1. Limited communication range.
2. Generally lower data rates than Wi-Fi.
3. Can experience interference in the 2.4 GHz band.
4. Battery consumption increases during continuous communication.
5. Security risks may occur if devices are not configured properly.

### **8. Applications of Bluetooth**

- Wireless headphones and speakers.
- Wireless keyboards and mice.
- Smartwatches and fitness bands.
- File sharing between devices.
- Smart home devices.
- Medical monitoring devices.
- Wireless communication in vehicles.

## **Part B: Interference Between Bluetooth and IEEE 802.11**

### **1. Introduction**

Bluetooth and IEEE 802.11 (Wi-Fi) are two popular wireless communication technologies.

Both Bluetooth and Wi-Fi can operate in the **2.4 GHz ISM frequency band**.

When Bluetooth and Wi-Fi devices operate close to each other, their signals may overlap and cause interference.

This interference can reduce the performance of both communication systems.&#x20;

![alt text](image-4.png)

### **2. Why Does Interference Occur?**

Interference occurs mainly because both technologies share the same frequency band but use different methods of transmitting data.

**Bluetooth:**

- Uses Frequency Hopping Spread Spectrum (FHSS).
- Continuously changes its operating frequency.
- Classic Bluetooth changes frequency rapidly, approximately 1600 times per second.

**IEEE 802.11 Wi-Fi:**

- Uses a fixed channel for communication in the 2.4 GHz band.
- IEEE 802.11b uses Direct Sequence Spread Spectrum (DSSS).
- IEEE 802.11g uses OFDM for its main high-rate operation.

When a Bluetooth device hops to a frequency occupied by an active Wi-Fi transmission, interference may occur.

### **3. Effects of Interference**

1\. **Packet Loss:** Data packets may be lost due to overlapping transmissions.

2\. **Reduced Data Rate:** Communication speed may decrease.

3\. **Retransmission:** Lost packets may need to be transmitted again.

4\. **Audio Disturbance:** Bluetooth headphones may experience interruptions or audio drops.

5\. **Reduced Network Performance:** Both Bluetooth and Wi-Fi communication may be affected.


### **4. Techniques to Reduce Interference**

**1. Adaptive Frequency Hopping (AFH)**

- Bluetooth identifies frequencies affected by interference.
- It avoids using those frequencies.
- It uses other available frequencies for communication.
- It improves coexistence with Wi-Fi.

![alt text](image-5.png)

**2. Proper Channel Selection**

- Wi-Fi can use less-overlapping channels.
- In the 2.4 GHz band, channels 1, 6 and 11 are commonly selected in many regions.

**3. Increasing Physical Distance**

- Keep Bluetooth and Wi-Fi devices away from each other when possible.
- This can reduce the strength of unwanted interfering signals.

**4. Power Control**

\- Using appropriate transmission power helps reduce unnecessary interference.

**5. Time Division / Coordinated Transmission**

- Bluetooth and Wi-Fi transmissions can be coordinated to avoid transmitting simultaneously.
- This is particularly useful when both radios are present in the same device.


Bluetooth® Technology Website+1

### **5. Difference Between Bluetooth and IEEE 802.11**

| Bluetooth                                | IEEE 802.11 (Wi-Fi)                 |
| ---------------------------------------- | ----------------------------------- |
| Designed for WPAN                        | Designed for WLAN                   |
| Short-range communication                | Local area communication            |
| Generally low power                      | Generally higher power              |
| Uses frequency hopping in classic BR/EDR | Uses fixed Wi-Fi channels           |
| Connects personal devices                | Connects devices to a local network |
| Example: Wireless headphones             | Example: Wi-Fi router               |

## **Quick Hinglish Summary**

### **Bluetooth Technology**

Bluetooth ek short-range wireless technology hai jo bina cable ke devices ko connect karti hai.

Jaise mobile se earbuds connect karna ya laptop se wireless mouse connect karna.

Important points:

- 2.4 GHz ISM band use karta hai.
- Low power consumption hota hai.
- FHSS technique use karta hai.
- Piconet = One central device + multiple peripheral devices.
- Scatternet = Multiple interconnected piconets.

### **Bluetooth and Wi-Fi Interference**

Bluetooth aur Wi-Fi dono 2.4 GHz frequency band use kar sakte hain.

Isliye jab dono paas mein simultaneously operate karte hain, toh unke signals overlap ho sakte hain.

Isse:

- Packet loss ho sakta hai.
- Internet speed ya data rate reduce ho sakta hai.
- Bluetooth audio mein interruption aa sakta hai.

**Solution: Adaptive Frequency Hopping (AFH)**

Bluetooth interference detect karke affected frequencies ko avoid karta hai aur doosri available frequencies par communication karta hai.

**Yaad rakhna:**

- Bluetooth = FHSS
- Wi-Fi 802.11b = DSSS
- Wi-Fi 802.11g = OFDM
- Interference reason = Shared 2.4 GHz band
- Main solution = Adaptive Frequency Hopping

## **Important Questions for Exams**

1. Explain Bluetooth technology with its characteristics and applications.
2. Explain the architecture of Bluetooth with piconet and scatternet.
3. Explain the working of Bluetooth technology.
4. Explain interference between Bluetooth and IEEE 802.11.
5. What is Adaptive Frequency Hopping? How does it reduce interference?
6. Differentiate between Bluetooth and Wi-Fi.

Both topics completed

**Next topic: Ad-hoc Networks.**