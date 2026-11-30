# **Module III – Cell Coverage for Signal and Traffic**

## **Topic 4: Propagation at Near and Long Distances**

### **1. Introduction**

In cellular communication, radio signals travel from a transmitting antenna (Base Station) to a receiving antenna (Mobile Station).

The strength of the received signal depends on the distance between the transmitter and receiver, antenna heights, frequency and surrounding environment.

Radio propagation is generally studied in two distance regions:

1. **Propagation at Near Distances (Near-Distance Propagation)**
2. **Propagation at Long Distances (Long-Distance Propagation)**

These regions behave differently because the effect of direct waves, reflected waves and obstacles changes with distance.

## **2. Propagation at Near Distances**

Near-distance propagation refers to radio signal propagation when the mobile receiver is relatively close to the transmitting base station.

In this region, the direct signal is generally strong, and the received power is mainly influenced by the direct path and nearby reflected signals.

![alt text](image-2.png)

### **Characteristics**

1. **Strong Signal Strength:** The receiver is close to the transmitter, so the received signal is generally strong.
2. **Free-Space Propagation:** Under clear line-of-sight conditions, signal power approximately decreases with the square of distance.
3. **Direct Wave Dominance:** The direct wave may be stronger than reflected waves.
4. **Less Path Loss:** Compared with longer distances, the signal generally experiences lower overall path loss.
5. **Local Reflections:** Buildings, ground and other nearby objects can cause multipath fading.

### **Free-Space Path Loss Model**

For ideal free-space propagation:

\[ P_r \propto \frac{1}{d^2} \]

Where:

- \(P_r\) = Received power.
- \(d\) = Distance between transmitter and receiver.

This means that when distance doubles, received power becomes approximately one-fourth, assuming all other factors remain constant.

## **3. Propagation at Long Distances**

Long-distance propagation refers to radio signal propagation when the receiver is far away from the transmitting base station.

At longer distances, the signal becomes weaker because of path loss, and reflected waves can significantly affect the received signal.

![alt text](image-3.png)

### **Characteristics**

1. **Weak Signal Strength:** The received signal becomes weaker as distance increases.
2. **Higher Path Loss:** The radio signal loses more power over a longer transmission distance.
3. **Multipath Effects:** Reflected and scattered waves may combine with the direct wave and cause fading.
4. **Obstruction Effects:** Buildings, hills and vegetation can further weaken the signal.
5. **Greater Coverage Challenges:** Maintaining reliable communication becomes more difficult at longer distances.

### **Two-Ray Ground Reflection Model**

At sufficiently large distances over relatively flat surfaces, the two-ray ground reflection model is often used.

It considers two main signal paths:

- Direct path from transmitter to receiver.
- Reflected path from ground to receiver.

For the ideal far-distance region of this model:

\[ P_r \propto \frac{1}{d^4} \]

This means signal power decreases more rapidly with distance than in ideal free-space propagation.

## **4. Difference Between Near-Distance and Long-Distance Propagation**

| Near-Distance Propagation                                    | Long-Distance Propagation                                        |
| ------------------------------------------------------------ | ---------------------------------------------------------------- |
| Receiver is relatively close to transmitter.                 | Receiver is far from transmitter.                                |
| Received signal is generally stronger.                       | Received signal is generally weaker.                             |
| Free-space model may be suitable under clear LOS conditions. | Two-ray or other empirical propagation models may be required.   |
| Path loss is generally lower.                                | Path loss is generally higher.                                   |
| Direct signal may dominate.                                  | Reflection and other propagation effects can become significant. |
| Coverage is usually easier to maintain.                      | Maintaining reliable communication is more challenging.          |

## **5. Important Concept: Distance and Signal Power**

The following formulas are important for understanding the difference:

**Free-space model:**

\[ P_r \propto \frac{1}{d^2} \]

**Two-ray model at sufficiently large distances:**

\[ P_r \propto \frac{1}{d^4} \]

Here, \(d\) represents the distance between transmitter and receiver.

**Understanding the relationship**

![alt text](image-4.png)

![alt text](image-5.png)

## **Hinglish Summary**

- **Near-distance propagation:** Jab mobile receiver base station ke paas hota hai, signal generally strong hota hai. Clear line-of-sight mein free-space model apply ho sakta hai.
- **Long-distance propagation:** Jab receiver door hota hai, signal weak hota jata hai aur path loss badhta hai.
- Near distance ke liye free-space relationship:

\[ P_r \propto 1/d^2 \]

\- Long distance ke ideal two-ray model ke liye:

\[ P_r \propto 1/d^4 \]

\- Long distance par ground reflection, multipath aur obstacles ka effect important ho sakta hai.

## **Important Exam Questions**

1. Explain radio wave propagation at near distances.
2. Explain radio wave propagation at long distances.
3. Differentiate between near-distance and long-distance propagation.
4. Explain free-space and two-ray ground reflection models.

**Exam tip:** Is topic mein \(1/d^2\) aur \(1/d^4\) relationships ka difference, unki conditions aur two-ray model ka diagram particularly important hain.

*One clarification:* Near-distance and long-distance are not universal fixed distance ranges. The transition depends on antenna heights, frequency and the propagation model being used.