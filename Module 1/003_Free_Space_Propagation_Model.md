# **Free Space Propagation Model**

## **1. Introduction**

The Free Space Propagation Model is used to calculate the strength of a radio signal when it travels from a transmitter to a receiver through free space without any obstacles.

It assumes that there is a clear **Line of Sight (LOS)** between the transmitter and receiver.

**Example:** Communication between two antennas placed on tall towers with no obstacles between them.

## **2. Assumptions**

1. There are no obstacles between transmitter and receiver.
2. The signal travels directly from transmitter to receiver.
3. There is no reflection, diffraction, or scattering.
4. Both antennas are in free space.
5. Signal power decreases as the distance increases.

## **3. Friis Transmission Equation**

The Friis transmission equation is used to calculate the received power in free space.

**Formula:**

![alt text](image-2.png)

**Important:** If distance increases, received power decreases.

## **4. Free Space Path Loss (FSPL)**

Free Space Path Loss is the reduction in signal power as it travels through free space.

**Formula:**

![alt text](image-1.png)

**Important:** This formula is valid with frequency in MHz and distance in km.

## **5. Effect of Distance and Frequency**

- When distance increases, path loss increases.
- When frequency increases (at the same distance), free-space path loss also increases.
- Higher path loss means lower received signal power for the same transmitted power and antenna gains.

## **6. Advantages**

1. Simple mathematical model.
2. Easy to calculate received signal power.
3. Useful for satellite communication.
4. Useful for unobstructed line-of-sight communication.

## **7. Limitations**

1. Assumes no obstacles.
2. Does not consider reflection, diffraction, or scattering.
3. Does not consider multipath fading.
4. Not suitable for complex indoor and urban environments without additional modelling.

## **8. Hinglish Explanation**

Free Space Propagation Model ka matlab hai ki radio signal bina kisi obstacle ke directly transmitter se receiver tak travel karta hai.

Maan lo ek tower signal transmit kar raha hai aur doosra tower us signal ko receive kar raha hai. Dono ke beech koi building ya tree nahi hai.

- Distance badhega toh received signal weak hoga.
- Frequency badhne par same distance ke liye free-space path loss badhega.
- Signal strength calculate karne ke liye Friis equation use hoti hai.

## **9. Quick Revision**

| Term           | Meaning                                 |
| -------------- | --------------------------------------- |
| Free Space     | Obstacle-free environment               |
| LOS            | Line of Sight                           |
| Friis Equation | Calculates received power               |
| FSPL           | Loss of signal power during propagation |
| Wavelength     | Distance covered by one complete wave   |

**Important formulas to remember:**

![alt text](image.png)

\\[ P_r=P_tG_tG_r\left(\frac{\lambda}{4\pi d}\right)^2 \\]

\\[ FSPL(dB)=20\log\_{10}\left(\frac{4\pi d}{\lambda}\right) \\]

Topic completed

**Next topic: Two-Ray Ground Reflection Model.**