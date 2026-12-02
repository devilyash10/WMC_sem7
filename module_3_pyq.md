

## **Q1. What are path loss models in mobile signal propagation? Discuss.**

**Path loss** is the reduction in signal power as a radio wave travels from transmitter to receiver.

Path loss models are used to predict received signal strength and determine the coverage area of a cellular network.

Important path loss models:

1. **Free Space Model:** Assumes an unobstructed path between transmitter and receiver.
2. **Log-Distance Model:** Path loss increases with distance according to the path loss exponent.
3. **Log-Normal Shadowing Model:** Considers additional signal loss due to buildings, trees and other obstacles.
4. **Okumura-Hata Model:** An empirical model used for predicting propagation loss in urban, suburban and rural areas.

**Importance:** Helps in network planning, base station placement, coverage prediction and transmission power calculation.

## **Q2. What is Lee's Point-to-Point Model? Write its advantages.**

Lee's model is an empirical radio propagation model used to predict signal strength and path loss in mobile communication systems.

The point-to-point approach estimates signal propagation between a specific transmitter and receiver by considering the actual terrain and propagation conditions along the path.

**Important factors:**

- Distance between transmitter and receiver.
- Transmitting and receiving antenna heights.
- Operating frequency.
- Terrain profile and obstacles.
- Transmitter power and antenna characteristics.

**Advantages:**

1. Provides location-specific signal strength prediction.
2. Considers terrain and environmental conditions.
3. Helps in selecting suitable base station locations.
4. Improves cellular coverage planning.
5. Useful for estimating path loss between two specific points.

## **Q3. Explain the relation between antenna height and frequency of signal.**

Antenna height and signal frequency both affect radio signal propagation and coverage.

**Effect of antenna height:**

- Increasing base station antenna height generally increases coverage distance.
- Higher antennas improve line-of-sight communication.
- Lower antennas are useful for smaller cells.
- Excessive height may increase interference with distant cells.

**Effect of frequency:**

- Higher frequency generally experiences greater free-space path loss at the same distance.
- Lower frequencies generally provide better coverage and penetrate obstacles more effectively.
- Higher frequencies are more easily affected by certain obstructions and may require more base stations.

**Conclusion:** Higher antenna height generally improves coverage, while lower frequencies generally provide better propagation and wider coverage.

## **Q4. Explain how to obtain mobile point-to-point propagation over a flat open area.**

Propagation over a flat open area can be estimated using the **Two-Ray Ground Reflection Model**.

It considers two signal paths:

1. Direct path: Signal travels directly from transmitter to receiver.
2. Reflected path: Signal reaches the receiver after reflection from the ground.

[en.wikipedia.org](https://en.wikipedia.org/wiki/Two-ray_ground-reflection_model?utm_source=chatgpt.com)

**Working:**

1. Determine transmitter and receiver antenna heights.
2. Calculate the direct and ground-reflected path distances.
3. Consider the phase difference between the two signals.
4. Combine both signals to estimate received power.
5. Calculate path loss based on transmitted and received power.

For sufficiently large distances, the received power can be approximated by:

\\[ P_r=\frac{P_tG_tG_r h_t^2h_r^2}{d^4} \\]

Where:

- \\(P_r\\) = Received power.
- \\(P_t\\) = Transmitted power.
- \\(G_t,G_r\\) = Antenna gains.
- \\(h_t,h_r\\) = Transmitter and receiver antenna heights.
- \\(d\\) = Distance between antennas.

**Important:** In the far-distance region, received power is approximately proportional to \\(1/d^4\\).

## **Q5. Explain the relation between antenna height and frequency of signal.**

Repeated question – Same as Q3

Refer to **Q3**. The answer is exactly the same; no need to prepare it separately.

## **Q6. Describe MAC management in IEEE 802.11.**

MAC management in IEEE 802.11 controls the activities required to establish, maintain and terminate wireless connections.

Important MAC management functions:

1. **Scanning:** Searches for available wireless networks and access points.
2. **Authentication:** Verifies the identity of a wireless station before network access.
3. **Association:** Connects a wireless station to an Access Point.
4. **Reassociation:** Allows a station to connect to another Access Point when moving between cells.
5. **Disassociation:** Terminates the association between a station and an Access Point.
6. **Deauthentication:** Ends the authentication relationship.
7. **Synchronization:** Maintains timing synchronization between wireless stations and the network.
8. **Power Management:** Allows devices to enter sleep mode to save battery power.
9. **Beacon Management:** Access Points periodically transmit beacon frames containing network information.

**Conclusion:** MAC management helps in network discovery, connection establishment, mobility, synchronization and power saving.

## **Q7. What do you mean by Mobile-to-Mobile Propagation?**

Mobile-to-mobile propagation refers to radio signal transmission between two mobile devices, where both transmitter and receiver are moving.

Unlike conventional cellular communication, it does not necessarily require a fixed base station between the communicating devices.

**Characteristics:**

1. **Multipath Propagation:** Signals reach the receiver through different paths.
2. **Doppler Effect:** Relative movement changes the received signal frequency.
3. **Path Loss:** Signal strength decreases as distance increases.
4. **Shadowing:** Buildings, trees and vehicles block or weaken signals.
5. **Time-Varying Channel:** Movement of both devices causes continuous changes in signal strength.

**Applications:**

- Vehicle-to-vehicle communication.
- Wireless ad-hoc networks.
- Direct device-to-device communication.
- Intelligent transportation systems.

## **Q8. Explain Free Space Propagation Model.**

The Free Space Propagation Model describes radio signal transmission between two antennas in an ideal environment without obstacles, reflection or absorption.

It assumes a clear Line of Sight (LOS) between transmitter and receiver.

**Friis Transmission Equation:**

\\[ P_r=P_tG_tG_r\left(\frac{\lambda}{4\pi d}\right)^2 \\]

Where:

- \\(P_r\\) = Received power.
- \\(P_t\\) = Transmitted power.
- \\(G_t\\) = Transmitting antenna gain.
- \\(G_r\\) = Receiving antenna gain.
- \\(\lambda\\) = Wavelength.
- \\(d\\) = Distance between antennas.

**Free Space Path Loss:**

\\[ FSPL=20\log\_{10}\left(\frac{4\pi d}{\lambda}\right) \\]

Or:

\\[ FSPL=32.44+20\log\_{10}(f)+20\log\_{10}(d) \\]

Here, frequency is in MHz and distance is in kilometres.

**Characteristics:**

1. Assumes an unobstructed LOS path.
2. Signal strength decreases as distance increases.
3. Path loss increases with frequency for a fixed distance.
4. Doubling the distance increases path loss by approximately 6 dB.

**Applications:** Satellite communication, space communication and ideal LOS wireless links.

## **Last-minute revision checklist**

**Revision progress**

0/7

Path loss: definition and four models

Lee's point-to-point model and advantages

Antenna height and frequency relationship

Two-ray ground reflection model and formula

IEEE 802.11 MAC management functions

Mobile-to-mobile propagation and characteristics

Free-space model and Friis equation

**Most important formulas to remember:**

| Topic                               | Formula                       |
| ----------------------------------- | ----------------------------- |
| Free-space received power           | \\(P_r\propto 1/d^2\\)        |
| Two-ray far-distance received power | \\(P_r\propto 1/d^4\\)        |
| Free-space path loss                | \\(32.44+20\log f+20\log d\\) |

**Exam strategy:** Give special attention to the Free Space Model, Two-Ray Model, MAC Management and Lee's Model. Learn the definitions, working and formulas rather than memorising long paragraphs.