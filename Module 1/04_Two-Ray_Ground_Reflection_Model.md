# **Two-Ray Ground Reflection Model**

## **1. Introduction**

The Two-Ray Ground Reflection Model is a radio propagation model that considers two paths through which a signal travels from the transmitter to the receiver:

1. **Direct Path:** The signal travels directly from the transmitter to the receiver.
2. **Reflected Path:** The signal reaches the receiver after reflecting from the ground.

It is commonly used to study wireless communication between antennas located near the ground.

[en.wikipedia.org](https://en.wikipedia.org/wiki/Two-ray_ground-reflection_model?utm_source=chatgpt.com)

## **2. Working**

1. The transmitter sends radio signals towards the receiver.
2. One signal travels directly to the receiver.
3. Another signal travels towards the ground and gets reflected.
4. Both signals reach the receiver.
5. These two signals combine and may increase or decrease the received signal strength.

**Important:** The two signals may interfere constructively or destructively depending on their phase difference.

## **3. Important Parameters**

- \\(h_t\\) = Height of transmitting antenna.
- \\(h_r\\) = Height of receiving antenna.
- \\(d\\) = Distance between transmitter and receiver.
- \\(P_t\\) = Transmitted power.
- \\(P_r\\) = Received power.
- \\(\lambda\\) = Wavelength.

## **4. Received Power Equation**

For the commonly used large-distance approximation of the two-ray ground reflection model:

![alt text](image-4.png)

Where antenna gains are expressed as linear values.

**Important:** This approximation is generally used for distances beyond the crossover distance.

## **5. Crossover Distance**

Crossover distance is the distance beyond which the two-ray ground reflection model is generally used instead of the free-space model.

Formula:

![alt text](image-5.png)

Where:

![alt text](image-6.png)

## **6. Advantages**

1. Considers both direct and ground-reflected signals.
2. More realistic than the free-space model for many ground-level communication environments.
3. Useful for studying mobile communication.
4. Considers the effect of antenna heights.

## **7. Limitations**

1. Assumes a flat reflecting ground surface.
2. Considers only two propagation paths.
3. Does not properly model multiple reflections and scattering.
4. Not suitable for complex environments with many obstacles.

## **8. Difference Between Free Space and Two-Ray Ground Reflection Model**

| Free Space Model                        | Two-Ray Model                                                           |
| --------------------------------------- | ----------------------------------------------------------------------- |
| Considers one direct path.              | Considers direct and reflected paths.                                   |
| Assumes no obstacles or reflections.    | Considers ground reflection.                                            |
| Path loss is proportional to \\(d^2\\). | At large distances, received power decreases proportional to \\(d^4\\). |
| Used for unobstructed communication.    | Used for communication affected by ground reflection.                   |

## **9. Hinglish Explanation**

Maan lo ek mobile tower signal transmit kar raha hai aur ek mobile phone signal receive kar raha hai.

Receiver ko signal do ways se milta hai:

- **Direct signal:** Tower se seedha mobile tak.
- **Reflected signal:** Tower se ground par reflect hokar mobile tak.

Dono signals receiver par combine hote hain. Kabhi signal strong hota hai aur kabhi weak, depending on their phase difference.

Isi concept ko Two-Ray Ground Reflection Model kehte hain.

## **10. Quick Revision**

| Concept            | Remember                                                             |
| ------------------ | -------------------------------------------------------------------- |
| Direct path        | Signal travels directly                                              |
| Reflected path     | Signal reflects from ground                                          |
| Two-ray model      | Two propagation paths                                                |
| Crossover distance | Distance separating the commonly used free-space and two-ray regions |

**Important formulas:**

Received power:

![alt text](image-3.png)

**Next topic:** Path Loss and Shadowing.