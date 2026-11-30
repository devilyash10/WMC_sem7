# **Doppler Shift and Doppler Spread**

## **1. Doppler Shift**

### **Definition**

Doppler Shift is the change in the frequency of a received radio signal due to the relative movement between the transmitter and receiver.

When a mobile device moves towards or away from a transmitting antenna, the frequency of the received signal changes.

- When the receiver moves **towards** the transmitter, the received frequency increases.
- When the receiver moves **away** from the transmitter, the received frequency decreases.

### **How Doppler Shift Works**

Imagine a person using a mobile phone while travelling in a car.

1. A mobile tower transmits a signal at a fixed frequency.
2. The car moves towards or away from the tower.
3. Due to this movement, the frequency received by the mobile phone changes.
4. This change in frequency is called Doppler Shift.

motionshorter arrival gaphigher pitch

![alt text](image-10.png)

![alt text](image-11.png)

![alt text](image-12.png)

![alt text](image-13.png)

### **Doppler Shift Formula**

![alt text](image-14.png)

**Note:** The sign depends on the direction of movement. The formula gives zero shift when motion is perpendicular to the signal direction.

Since:

![alt text](image-15.png)

### **Important Points**

1. Doppler shift depends on the speed of the mobile device.
2. It also depends on the carrier frequency.
3. Higher speed generally produces a larger Doppler shift.
4. Higher carrier frequency produces a larger Doppler shift for the same speed and direction.
5. It affects mobile communication, especially when users are moving at high speeds.

**Example:** A person travelling in a train may experience Doppler shift because the mobile phone is moving relative to the mobile tower.

## **2. Doppler Spread**

### **Definition**

Doppler Spread is the range of different Doppler frequencies present in the received signal due to multipath propagation and relative movement between the transmitter and receiver.

In simple words, when a mobile device moves, signals arriving through different paths may experience different Doppler shifts. The range of these frequency shifts is called Doppler Spread.

### **How Doppler Spread Works**

1. The transmitter sends a radio signal.
2. The signal reaches the receiver through multiple paths.
3. The receiver or surrounding objects may be moving.
4. Signals arriving from different directions experience different Doppler shifts.
5. The difference between the maximum and minimum Doppler frequencies produces Doppler Spread.

### **Formula**

For an ideal isotropic scattering environment:

![alt text](image-16.png)

Doppler Spread is measured in Hertz (Hz).

### **Effects of Doppler Spread**

1. Causes rapid changes in the wireless channel.
2. Can produce fast fading.
3. Affects signal quality.
4. Can make reliable data transmission difficult at high mobile speeds.

## **3. Difference Between Doppler Shift and Doppler Spread**

| Doppler Shift                                                  | Doppler Spread                                                            |
| -------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Change in received signal frequency due to relative movement.  | Range of Doppler frequencies in the received signal.                      |
| Can occur for a single propagation path.                       | Generally occurs due to multiple paths with different arrival directions. |
| Depends on speed, carrier frequency and direction of movement. | Depends on the range of Doppler shifts.                                   |
| Measured in Hz.                                                | Measured in Hz.                                                           |
| Can increase or decrease received frequency.                   | Causes spreading of the received signal spectrum.                         |

## **4. Relationship Between Doppler Spread and Coherence Time**

- Doppler Spread indicates how much the received signal frequency is spread.
- Coherence Time indicates how long the wireless channel remains approximately unchanged.

**Important relationship:**

Higher Doppler Spread means shorter Coherence Time.

This means when a mobile device moves faster, the wireless channel changes more quickly.

## **5. Hinglish Explanation**

Let's understand both concepts with a simple example.

Imagine you are travelling in a moving car and using your mobile phone.

**Doppler Shift:**

Car move kar rahi hai, isliye mobile tower se receive hone wale signal ki frequency change ho sakti hai.

- Tower ki taraf move karoge → frequency increase hogi.
- Tower se door move karoge → frequency decrease hogi.

**Doppler Spread:**

Mobile tower ka signal tumhare phone tak multiple paths se pahunchta hai. Har path ka direction different ho sakta hai.

Isliye har signal ko different Doppler shift mil sakta hai.

In sabhi Doppler frequencies ke range ko Doppler Spread kehte hain.

**Remember:**

- Doppler Shift = Change in frequency.
- Doppler Spread = Range of frequency shifts.

## **6. Quick Revision**

| Term                | Remember                                               |
| ------------------- | ------------------------------------------------------ |
| Doppler Shift       | Change in received frequency                           |
| Doppler Spread      | Range of Doppler frequencies                           |
| Main cause          | Relative movement                                      |
| Unit                | Hertz (Hz)                                             |
| High Doppler Spread | Faster channel variations                              |
| Coherence Time      | Time for which channel remains approximately unchanged |

**Important formulas:**

![alt text](image-17.png)

**Next topic:** Coherence Bandwidth and Coherence Time.