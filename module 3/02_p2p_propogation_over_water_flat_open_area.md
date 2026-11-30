# **Module III – Cell Coverage for Signal and Traffic**

## **Topic 2: Propagation over Water or Flat Open Areas**

### **1. Introduction**

Radio wave propagation over water or flat open areas refers to the transmission of radio signals over a smooth, unobstructed surface, such as a sea, lake or plain land.

In such areas, there are very few obstacles like buildings, trees and hills. Therefore, radio signals can travel over longer distances with less obstruction.

However, the received signal is affected by both the **direct wave and the reflected wave**.

### **2. Two-Ray Ground Reflection Model**

The two-ray ground reflection model is commonly used to explain radio propagation over flat open areas.

In this model, the receiver gets two main signals:

1. **Direct Wave:** The radio signal travels directly from the transmitting antenna to the receiving antenna.
2. **Reflected Wave:** The radio signal reaches the receiver after reflecting from the ground or water surface.

![alt text](image.png)

[en.wikipedia.org](https://en.wikipedia.org/wiki/Two-ray_ground-reflection_model?utm_source=chatgpt.com)

Both waves combine at the receiving antenna.

- If they combine constructively, the received signal becomes stronger.
- If they combine destructively, the received signal becomes weaker.

This phenomenon is called multipath interference.

### **3. Characteristics of Propagation over Water or Flat Areas**

1. **Less Obstruction:** There are fewer buildings, trees and other obstacles.
2. **Longer Transmission Distance:** Radio signals can travel over longer distances.
3. **Ground Reflection:** Water and smooth ground surfaces can reflect radio waves.
4. **Multipath Propagation:** Direct and reflected signals may interfere with each other.
5. **Large Coverage Area:** A base station may cover a larger area compared with a dense urban environment, depending on antenna height and other conditions.

### **4. Received Power in the Two-Ray Model**

For sufficiently large transmitter-receiver separation, the ideal two-ray ground reflection model gives:

\[ P_r \propto \frac{1}{d^4} \]

Where:

- \(P_r\) = Received signal power.
- \(d\) = Distance between transmitter and receiver.

This means that received power decreases approximately with the fourth power of distance in the far-distance region of the ideal model.

The corresponding path loss exponent is approximately 4.

**Important:** This relationship applies under the assumptions of the ideal two-ray model, beyond its breakpoint distance. Actual propagation over water or land may differ due to surface roughness, antenna height and atmospheric conditions.

### **5. Applications**

- Marine and ship communication.
- Communication across lakes and rivers.
- Coastal communication systems.
- Wireless communication in open rural areas.
- Communication across flat agricultural land.

### **Hinglish Summary**

- Water ya flat open area mein buildings aur obstacles kam hote hain.
- Radio signal receiver tak do paths se pahunch sakta hai:
  - Direct wave
  - Reflected wave
- Dono waves combine hokar signal ko strong ya weak kar sakti hain.
- Isse multipath interference kehte hain.
- Two-ray model ke according, sufficiently large distance par received power approximately \(1/d^4\) ke proportional hoti hai.

### **Important Exam Questions**

1. Explain radio wave propagation over water or flat open areas.
2. Explain the two-ray ground reflection model with a neat diagram.
3. What are direct and reflected waves?
4. Explain how multipath interference affects received signal power.

**Exam tip:** Two-ray ground reflection model ka diagram aur \(P_r \propto 1/d^4\) relationship zaroor yaad rakhna.