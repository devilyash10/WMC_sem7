# **Multipath Propagation and Small-Scale Fading**

## **1. Multipath Propagation**

### **Definition**

Multipath propagation is a phenomenon in which a transmitted radio signal reaches the receiver through multiple different paths instead of following only one direct path.

This happens because radio waves undergo reflection, diffraction, and scattering due to obstacles such as buildings, trees, walls, and other objects.

### **Working**

1. The transmitter sends a radio signal.
2. The signal travels through different paths.
3. Some signals reach the receiver directly.
4. Other signals reach the receiver after reflection, diffraction, or scattering.
5. All these signals combine at the receiver.

[Typical scenario illustrating multipath propagation in mobile... | Download Scientific Diagram](https://images.openai.com/static-rsc-4/k_XGm8t70g4OjjWu7vj6p3Qs6LTPfz2P9o0v-ATAjka4DynE4K6b3GkOlwlNLe2imDJDqQCgmCt3rOQmffUZNKX9AXLsAiOHN9cXnLfh7Hb1fBqRwkhJ4VdUzKt5I7fMw1dRw3S2vHKDzTbPSfLZADv0WVA5hLkVaz2T38aXDIU?purpose=inline)

[researchgate.net](https://www.researchgate.net/figure/Typical-scenario-illustrating-multipath-propagation-in-mobile-communications-The-forward_fig1_332583980?utm_source=chatgpt.com)

### **Effects of Multipath Propagation**

1. Signals reach the receiver at different times.
2. Signal strength may increase or decrease.
3. It can cause fading.
4. It may cause interference between received signals.
5. It can produce errors in transmitted data.

**Example:** When using a mobile phone inside a building, signals may reach the phone directly and after reflecting from walls.

## **2. Small-Scale Fading**

### **Definition**

Small-scale fading refers to rapid changes in the received signal strength over a short distance or a short period of time.

It mainly occurs due to multipath propagation and movement of the transmitter or receiver.

### **Causes of Small-Scale Fading**

1. **Multipath Propagation:** Multiple copies of a signal reach the receiver through different paths.
2. **Movement:** Movement of the mobile device changes the signal paths.
3. **Doppler Effect:** Movement causes a change in the received signal frequency.
4. **Phase Difference:** Multiple signals may combine constructively or destructively.

### **Types of Small-Scale Fading**

**1. Fast Fading**

- Signal strength changes very rapidly over a short period of time.
- It generally occurs when the receiver or surrounding objects move.
- It is strongly influenced by Doppler effects.

**Example:** A mobile user travelling at high speed may experience rapid signal variations.

**2. Slow Fading**

- Signal strength changes slowly over time or distance.
- It is commonly associated with shadowing caused by large obstacles.
- It occurs when a mobile device moves through different areas with different levels of obstruction.

**Example:** Signal strength gradually decreases when a person moves behind a large building.

## **3. Types of Fading Based on Multipath Characteristics**

There are two important types:

### **A. Flat Fading**

- All frequency components of the transmitted signal experience approximately the same fading.
- The signal strength changes, but the signal bandwidth is not significantly distorted by the channel.
- It occurs when the signal bandwidth is smaller than the channel coherence bandwidth.

### **B. Frequency Selective Fading**

- Different frequency components of the signal experience different levels of fading.
- It occurs due to different signal delays caused by multipath propagation.
- It can cause Inter-Symbol Interference (ISI).

## **4. Difference Between Flat and Frequency Selective Fading**

| Flat Fading                                           | Frequency Selective Fading                           |
| ----------------------------------------------------- | ---------------------------------------------------- |
| All frequency components fade approximately equally.  | Different frequency components fade differently.     |
| Does not significantly distort the signal waveform.   | Can distort the signal waveform.                     |
| Signal bandwidth is smaller than coherence bandwidth. | Signal bandwidth is larger than coherence bandwidth. |
| ISI is generally negligible.                          | ISI may occur.                                       |

## **5. Difference Between Multipath Propagation and Small-Scale Fading**

| Multipath Propagation                              | Small-Scale Fading                                    |
| -------------------------------------------------- | ----------------------------------------------------- |
| Signal reaches receiver through multiple paths.    | Rapid signal variations over short distances or time. |
| Caused by reflection, diffraction, and scattering. | Mainly caused by multipath and movement.              |
| It describes how signals travel.                   | It describes changes in received signal strength.     |
| It can produce fading.                             | It is one of the effects of multipath propagation.    |

## **6. Hinglish Explanation**

**Multipath Propagation:** Jab transmitter se nikla hua signal receiver tak different paths se pahunchta hai, toh use multipath propagation kehte hain.

For example, ek signal directly mobile tak aata hai aur doosra building se reflect hokar aata hai.

**Small-Scale Fading:** Jab received signal ki strength bahut chhoti distance ya time mein rapidly change hoti hai, use small-scale fading kehte hain.

Iske main reasons hain:

- Multiple signals ka receiver par pahunchna.
- Mobile device ka move karna.
- Signals ke beech phase difference.

**Simple trick:**

- Multipath = Multiple signal paths.
- Fading = Signal strength changing.
- Flat fading = All frequencies affected similarly.
- Frequency selective fading = Different frequencies affected differently.

## **7. Quick Revision**

| Topic                      | Important Point                                     |
| -------------------------- | --------------------------------------------------- |
| Multipath Propagation      | Signal reaches through multiple paths               |
| Small-Scale Fading         | Rapid signal variation over short distance/time     |
| Fast Fading                | Rapid changes in signal strength                    |
| Slow Fading                | Gradual changes due to shadowing                    |
| Flat Fading                | All frequency components affected similarly         |
| Frequency Selective Fading | Different frequency components affected differently |
| ISI                        | Inter-Symbol Interference                           |

Topic completed

**Next topic:** Doppler Shift and Doppler Spread.