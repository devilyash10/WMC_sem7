# **Module I – Path Loss Modeling**

## **1. Introduction**

Path loss modeling is used in wireless communication to estimate how much signal power is lost when a radio signal travels from a transmitter to a receiver.

As a radio signal travels through space, its power decreases due to distance, obstacles, reflection, diffraction and scattering.

**Path loss** is the reduction in signal power between the transmitting and receiving antennas.

It is an important concept in cellular network planning because it helps determine:

- The coverage area of a base station.
- The required transmission power.
- The suitable distance between base stations.
- The expected signal strength at a receiver.

## **2. Free Space Path Loss Model**

The free space path loss model assumes that the signal travels through an ideal environment without obstacles, reflection or absorption.

It is mainly applicable when there is a clear Line of Sight (LOS) between the transmitter and receiver.

The received power is given by the Friis transmission equation:

![alt text](image-41.png)

\[ P_r=P_tG_tG_r\left(\frac{\lambda}{4\pi d}\right)^2 \]

Where:

- \(P_r\) = Received power.
- \(P_t\) = Transmitted power.
- \(G_t\) = Transmitting antenna gain.
- \(G_r\) = Receiving antenna gain.
- \(\lambda\) = Wavelength.
- \(d\) = Distance between transmitter and receiver.

### **Free Space Path Loss Formula**
![alt text](image-42.png)
Path loss in decibels is:

\[ FSPL=20\log\_{10}\left(\frac{4\pi d}{\lambda}\right) \]

It can also be written as:

\[ \boxed{FSPL=32.44+20\log\_{10}(f)+20\log\_{10}(d)} \]

Here, frequency \(f\) is in MHz and distance \(d\) is in kilometres.

**Important observations:**

1. Path loss increases as distance increases.
2. Path loss increases as operating frequency increases, for the same distance.
3. Doubling the distance increases free-space path loss by approximately 6 dB.

## **3. Log-Distance Path Loss Model**

The free-space model is not suitable for every real-world environment because actual wireless signals encounter buildings, trees and other obstacles.

The log-distance path loss model estimates signal loss using a path loss exponent.

![alt text](image-43.png)

\[ \boxed{PL(d)=PL(d_0)+10n\log\_{10}\left(\frac{d}{d_0}\right)} \]

Where:

- \(PL(d)\) = Path loss at distance \(d\).
- \(PL(d_0)\) = Known path loss at reference distance \(d_0\).
- \(n\) = Path loss exponent.
- \(d\) = Distance between transmitter and receiver.

**Path loss exponent values (approximate):**

| Environment        | Path loss exponent (n) |
| ------------------ | ---------------------- |
| Free space         | 2                      |
| Urban area         | 2.7–3.5                |
| Suburban area      | 2.5–3                  |
| Indoor environment | 3–5                    |

A higher value of \(n\) indicates that signal power decreases more rapidly with distance.

## **4. Log-Normal Shadowing Model**

In real environments, obstacles such as buildings, trees and hills cause additional variations in received signal strength. This effect is known as shadowing.

The log-normal shadowing model extends the log-distance model by including a random shadowing component.

![alt text](image-44.png)

\[ \boxed{PL(d)=PL(d_0)+10n\log\_{10}\left(\frac{d}{d_0}\right)+X\_\sigma} \]

Where:

- \(PL(d_0)\) = Path loss at reference distance.
- \(n\) = Path loss exponent.
- \(X\_\sigma\) = Random shadowing component in dB.
- \(\sigma\) = Standard deviation of shadowing.

The shadowing component is normally distributed in dB, which means received signal strength varies around the average predicted value.

**Example:** Two mobile users at the same distance from a base station may receive different signal strengths because one is behind a building while the other has a relatively clear path.

## **5. Comparison of Path Loss Models**

| Model                      | Main assumption                             | Application                           |
| -------------------------- | ------------------------------------------- | ------------------------------------- |
| Free Space Model           | Clear, unobstructed path                    | Satellite and ideal LOS communication |
| Log-Distance Model         | Average path loss follows distance          | General wireless environments         |
| Log-Normal Shadowing Model | Includes random variations due to obstacles | Real-world cellular environments      |

## **6. Importance of Path Loss Modeling**

1. **Network Planning:** Helps determine the location and number of base stations.
2. **Coverage Prediction:** Estimates the area where a usable signal can be received.
3. **Power Control:** Helps determine the required transmission power.
4. **Interference Management:** Helps estimate signal levels from nearby cells.
5. **Frequency Planning:** Helps understand how operating frequency affects signal propagation.

### **Hinglish Summary**

Path loss modeling ka main purpose hai calculate karna ki transmitter se receiver tak travel karte time signal ki power kitni decrease hogi.

Three important models:

- **Free Space Model:** Ideal condition, koi obstacle nahi.
- **Log-Distance Model:** Distance badhne par path loss kaise increase hota hai.
- **Log-Normal Shadowing Model:** Distance ke saath buildings, trees aur obstacles ke additional effects bhi consider karta hai.

**Most important formulas:**

![alt text](image-40.png)

\[FSPL=32.44+20\log\_{10}(f)+20\log\_{10}(d)\]

\[PL(d)=PL(d_0)+10n\log\_{10}\left(\frac{d}{d_0}\right)\]

\[PL(d)=PL(d_0)+10n\log\_{10}\left(\frac{d}{d_0}\right)+X\_\sigma\]

### **Important Exam Questions**

1. Define path loss modeling. Explain the free-space path loss model with its formula.
2. Explain the log-distance path loss model.
3. What is the log-normal shadowing model? Explain its significance.
4. Compare free-space, log-distance and log-normal shadowing models.

**Exam tip:** Learn the three models and their formulas carefully. The log-distance and log-normal shadowing models are especially important because they represent practical wireless propagation more closely than the ideal free-space model.