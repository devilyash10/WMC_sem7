# **Coherence Bandwidth and Coherence Time**

## **1. Introduction**

In wireless communication, signals travel through multiple paths due to reflection, diffraction, and scattering.

Because of these different paths, signals may reach the receiver at different times. This creates variations in the received signal.

To understand how a wireless channel behaves, two important terms are used:

1. **Coherence Bandwidth**
2. **Coherence Time**

Both help us understand the behaviour of a wireless communication channel.

## **2. Coherence Bandwidth**

### **Definition**

Coherence Bandwidth is the range of frequencies over which a wireless channel behaves approximately the same way.

In simple words, it tells us how much frequency range can pass through a wireless channel without experiencing significantly different fading.

### **Explanation**

Consider a wireless signal containing multiple frequency components.

- If the frequency components are close to each other, they may experience almost the same fading.
- If the frequency components are far apart, they may experience different amounts of fading.

The frequency range over which the channel response remains approximately similar is called Coherence Bandwidth.

[File:Coherence bandwidth.png - Wikimedia Commons](https://images.openai.com/static-rsc-4/3aIhAI5XmFS5t6k1BcW9AcHH8z1lDtQh3Pl5I8qWp1T-mDMcYfZT9KL7L-NboM3o10VHWDubrv8nU07en5exK1GtsWs337JqBlEZqJ8MAFEHPe5FPnL3SCR3BM6JscutehhtOKrCak7uZNGmvF96C_EoWaTmVtCBBgiF9O_A2iQ?purpose=inline)

[commons.wikimedia.org](https://commons.wikimedia.org/wiki/File%3ACoherence_bandwidth.png?utm_source=chatgpt.com)

### **Factors Affecting Coherence Bandwidth**

Coherence Bandwidth mainly depends on **Multipath Delay Spread**.

- Low delay spread generally produces high coherence bandwidth.
- High delay spread generally produces low coherence bandwidth.

This means when signals arrive with large differences in their arrival times, the channel behaves differently over a smaller frequency range.

### **Formula**

A commonly used approximate relationship is:

![alt text](image-20.png)

**Note:** This is an approximate formula. The exact relationship depends on the correlation level used to define coherence bandwidth.

### **Example**

If a wireless channel has a large delay spread, its coherence bandwidth becomes smaller.

As a result, different frequency components of a wideband signal may experience different fading.

## **3. Coherence Time**

### **Definition**

Coherence Time is the time duration over which the wireless channel remains approximately unchanged.

In simple words, it tells us how long a wireless channel maintains similar characteristics before changing due to movement or environmental conditions.

### **Explanation**

Consider a person using a mobile phone while travelling in a car.

- When the car moves slowly, the wireless channel changes slowly.
- When the car moves faster, the wireless channel changes more rapidly.
- Therefore, the channel remains approximately unchanged for a shorter time.

This time duration is called Coherence Time.

[PPT - EE 6331, Spring, 2009 Advanced Telecommunication PowerPoint Presentation - ID:546501](https://images.openai.com/static-rsc-4/WMpRB7FawkEAolooQtW5PNsrKz_EmVhrikfDrLlijetphWrlBbBSUh2OK5hne1Ub3NfQwEBerzL_Zoyvm65h5WyuCenbeHD7-6LLUH3ueBcLUtWicSxXnUthSMJA7ip6tF27cvQTPQS2ozDcBpHGdtCLo7Qq4MfVLaK2NtPHLl0?purpose=inline)

[slideserve.com](https://www.slideserve.com/eddy/ee-6331-spring-2009-advanced-telecommunication?utm_source=chatgpt.com)

### **Factors Affecting Coherence Time**

Coherence Time mainly depends on Doppler Spread.

- High Doppler Spread → Low Coherence Time.
- Low Doppler Spread → High Coherence Time.

### **Formula**

![alt text](image-19.png)

**Note:** These are approximate relationships; the exact value depends on the definition of channel correlation.

### **Example**

When a mobile user travels at high speed, Doppler Spread increases and Coherence Time decreases.

This means the wireless channel changes more frequently.

## **4. Difference Between Coherence Bandwidth and Coherence Time**

| Coherence Bandwidth                                                      | Coherence Time                                                                       |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Represents the frequency range over which the channel behaves similarly. | Represents the time duration over which the channel remains approximately unchanged. |
| Depends mainly on delay spread.                                          | Depends mainly on Doppler Spread.                                                    |
| Measured in Hertz (Hz).                                                  | Measured in seconds.                                                                 |
| High delay spread results in low coherence bandwidth.                    | High Doppler Spread results in low coherence time.                                   |
| Related to frequency-selective fading.                                   | Related to time-selective fading.                                                    |

## **5. Relationship with Fading**

These two parameters help identify the type of fading experienced by a wireless signal.

### **Coherence Bandwidth and Fading**

- If signal bandwidth is smaller than coherence bandwidth, flat fading generally occurs.
- If signal bandwidth is greater than coherence bandwidth, frequency-selective fading may occur.

### **Coherence Time and Fading**

- If the signal's symbol duration is much smaller than coherence time, the channel remains approximately constant during a symbol.
- If the channel changes significantly during a symbol, time-selective fading may occur.

## **6. Hinglish Explanation**

Let's understand both concepts with simple examples.

**Coherence Bandwidth:**

Imagine ek wireless signal mein multiple frequencies hain.

Agar frequencies ek doosre ke close hain, toh channel unhe almost same way mein affect kar sakta hai.

Jis frequency range mein channel ka behaviour approximately same rehta hai, use Coherence Bandwidth kehte hain.

Yaad rakho:

- Delay Spread badhega → Coherence Bandwidth kam hogi.
- Delay Spread kam hoga → Coherence Bandwidth badhegi.

**Coherence Time:**

Imagine tum car mein mobile use kar rahe ho.

- Car slow hai toh wireless channel slowly change karega.
- Car fast hai toh wireless channel quickly change karega.

Jitne time tak channel approximately same rehta hai, use Coherence Time kehte hain.

Yaad rakho:

- Doppler Spread badhega → Coherence Time kam hoga.
- Doppler Spread kam hoga → Coherence Time badhega.

## **7. Quick Revision**

| Parameter           | Depends on     | High value means                                     |
| ------------------- | -------------- | ---------------------------------------------------- |
| Coherence Bandwidth | Delay Spread   | Channel remains similar over a wider frequency range |
| Coherence Time      | Doppler Spread | Channel remains similar for a longer time            |

**Important formulas:**

![alt text](image-18.png)

**Next topic:** Wireless Channel Models – Statistical Models (Rayleigh and Rician Fading).