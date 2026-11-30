# **Module III – Cell Coverage for Signal and Traffic**

## **Topic 5: Point-to-Point Prediction Model – Characteristics**

### **1. Introduction**

The **Point-to-Point Prediction Model** is a radio propagation prediction method used to estimate the signal strength between two specific locations: a transmitter and a receiver.

It predicts how much radio signal power will be received at a particular location by considering the terrain, obstacles, antenna heights and distance between the two points.

It is useful in cellular network planning to determine whether a base station can provide sufficient signal coverage to a mobile user.

![alt text](image-6.png)

### **2. Characteristics of Point-to-Point Prediction Model**

**1. Specific Transmitter and Receiver Locations**

- It considers one particular transmitting point and one receiving point.
- It predicts signal propagation along the path between them.

**2. Terrain Consideration**

- It considers the geographical features between the transmitter and receiver.
- Hills, valleys and uneven land can affect signal propagation.

**3. Obstacle Analysis**

- Buildings, trees and other obstacles may block or weaken radio signals.
- It helps identify possible obstructions in the communication path.

**4. Line-of-Sight (LOS) Analysis**

- It checks whether a direct path exists between the transmitting and receiving antennas.
- It also considers Fresnel zone clearance, which is important for reliable communication.

**5. Antenna Parameters**

The model considers:

- Transmitting antenna height.
- Receiving antenna height.
- Antenna gain and direction.
- Antenna polarization.

**6. Path Loss Calculation**

- It estimates the loss of signal power during propagation.
- Free-space loss, diffraction and other propagation effects may be considered depending on the model.

**7. Signal Strength Prediction**

- It estimates the received signal power at the receiver.
- This helps determine whether communication is possible with acceptable signal quality.

### **3. Applications**

1. Planning microwave point-to-point communication links.
2. Selecting suitable locations for cellular base stations.
3. Studying radio propagation over hills and uneven terrain.
4. Checking line-of-sight communication between two locations.
5. Estimating received signal strength and path loss.

### **4. Point-to-Point vs Point-to-Area Prediction**

| Point-to-Point Model                                   | Point-to-Area Model                            |
| ------------------------------------------------------ | ---------------------------------------------- |
| Predicts signal between two specific locations.        | Predicts coverage over a geographical area.    |
| Uses a specific transmitter-receiver path.             | Considers many possible receiver locations.    |
| Detailed terrain and obstacle analysis along the path. | Used to estimate general coverage patterns.    |
| Useful for individual communication links.             | Useful for cellular network coverage planning. |

### **Hinglish Summary**

Point-to-point prediction model mein transmitter aur receiver ki do fixed locations ke beech signal propagation predict kiya jata hai.

- Terrain aur obstacles consider karta hai.
- LOS aur Fresnel zone check karta hai.
- Antenna height aur gain consider karta hai.
- Path loss aur received signal strength calculate karne mein help karta hai.
- Cellular aur microwave link planning mein useful hai.

### **Important Exam Questions**

1. Explain the point-to-point prediction model and its characteristics.
2. Explain the factors considered in point-to-point radio propagation prediction.
3. Differentiate between point-to-point and point-to-area prediction models.

**Exam tip:** Definition ke saath terrain, obstacles, LOS, Fresnel zone, antenna parameters aur path loss ki characteristics explain karna. Ye is topic ke main points hain.