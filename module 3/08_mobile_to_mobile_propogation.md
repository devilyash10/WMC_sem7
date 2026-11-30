# **Module III – Cell Coverage for Signal and Traffic**

## **Topic 8: Mobile-to-Mobile Propagation**

### **1. Introduction**

Mobile-to-mobile propagation refers to the transmission of radio signals from one moving mobile device to another moving mobile device.

Unlike conventional cellular communication, where a fixed base station communicates with a mobile user, in mobile-to-mobile propagation both the transmitter and receiver are mobile.

It is commonly found in:

- Vehicle-to-vehicle (V2V) communication.
- Ad-hoc wireless networks.
- Direct communication between mobile devices.
- Intelligent transportation systems.

![alt text](image-9.png)

### **2. Working of Mobile-to-Mobile Propagation**

Mobile-to-mobile communication takes place in the following way:

1. The first mobile device transmits a radio signal.
2. The signal travels through the surrounding environment.
3. Buildings, vehicles, trees and other objects may reflect, scatter or diffract the signal.
4. The second mobile device receives the direct signal, reflected signals or both.
5. The receiver processes the received signal to recover the transmitted information.

Since both devices may be moving, their relative positions and velocities continuously change. This makes the received signal strength and quality vary with time.

### **3. Characteristics of Mobile-to-Mobile Propagation**

**1. Multipath Propagation:**\
Radio signals reach the receiver through multiple paths due to reflection, scattering and diffraction. These signals may combine constructively or destructively.

**2. Doppler Effect:**\
When the transmitter and receiver move relative to each other, the received frequency changes. This change is known as Doppler shift.

\[ f_d=\frac{v}{\lambda}\cos\theta \]

Where:

- \(f_d\) = Doppler frequency shift.
- \(v\) = Relative velocity component along the signal direction.
- \(\lambda\) = Wavelength.
- \(\theta\) = Angle between the direction of motion and signal propagation.

**3. Time-Varying Channel:**\
As both devices move, the propagation environment changes, causing variations in signal strength and quality.

**4. Shadowing:**\
Buildings, vehicles and other obstacles can block or weaken the radio signal.

**5. Path Loss:**\
Signal power decreases as the distance between the two mobile devices increases.

### **4. Difference Between Base Station-to-Mobile and Mobile-to-Mobile Propagation**

| Base Station-to-Mobile                                                    | Mobile-to-Mobile                                           |
| ------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Transmitter is generally fixed.                                           | Both transmitter and receiver are mobile.                  |
| One antenna is usually at a greater height.                               | Both antennas are generally at lower heights.              |
| Propagation environment has one mobile endpoint.                          | Propagation environment changes at both endpoints.         |
| Channel variation is mainly affected by mobile movement and surroundings. | Channel variation is affected by movement of both devices. |
| Used in conventional cellular networks.                                   | Used in V2V and direct device communication.               |

### **5. Challenges in Mobile-to-Mobile Propagation**

- **High signal variation:** Movement of both devices causes rapid changes in received signal strength.
- **Frequent fading:** Multipath signals can cause fluctuations in signal quality.
- **Doppler shift:** Relative movement changes the received frequency.
- **Obstruction:** Buildings and vehicles can block the direct communication path.
- **Unstable communication:** Changing distance and environment can make maintaining a reliable connection difficult.

### **6. Applications**

1. Vehicle-to-vehicle communication for road safety.
2. Emergency communication between mobile devices.
3. Wireless ad-hoc networks.
4. Intelligent transportation systems.
5. Direct device-to-device communication.

### **Hinglish Summary**

Mobile-to-mobile propagation mein dono communicating devices mobile hote hain. Koi fixed base station necessarily involved nahi hota.

Ismein dono devices ki movement ke kaaran:

- Multipath propagation hoti hai.
- Doppler shift occur hota hai.
- Signal strength continuously change hoti hai.
- Buildings aur vehicles signal ko obstruct kar sakte hain.

**Main point:** Mobile-to-mobile propagation mein transmitter aur receiver dono moving hote hain, isliye wireless channel continuously change hota rehta hai.

### **Important Exam Questions**

1. Explain mobile-to-mobile propagation and its characteristics.
2. Differentiate between base station-to-mobile and mobile-to-mobile propagation.
3. Explain the Doppler effect in mobile-to-mobile communication.
4. Discuss the challenges and applications of mobile-to-mobile propagation.