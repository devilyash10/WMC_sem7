# **MODULE I – WIRELESS NETWORKS AND RADIO PROPAGATION**

**Subject:** Wireless and Mobile Communication (IT72A)\
**Course:** B.Tech Information Technology – VII Semester\
**University:** RGPV

# **1. Module I – Syllabus**

According to the official RGPV syllabus, Module I contains the following topics:

1. Introduction of Wireless Networks.
2. Different Generations of Wireless Networks.
3. Characteristics of the Wireless Medium.
4. Radio Propagation Mechanisms.
5. Path Loss Modelling and Signal Coverage.
6. Effect of Multipath and Doppler.
7. Channel Measurement and Modelling Techniques.

# **2. Important Concepts – Quick Revision**

## **2.1 Introduction to Wireless Networks**

**Definition:** A wireless network is a communication network in which devices exchange information without physical cables, using electromagnetic waves.

**Examples:** Wi-Fi, Bluetooth, mobile networks and satellite communication.

**Types of Wireless Networks:**

| Type | Coverage                | Example                      |
| ---- | ----------------------- | ---------------------------- |
| WPAN | Personal area           | Bluetooth                    |
| WLAN | Home, office, building  | Wi-Fi                        |
| WMAN | Metropolitan area       | City-wide wireless broadband |
| WWAN | Large geographical area | Cellular network             |

**Important characteristics:**

- Mobility
- Flexibility
- Easy installation
- Shared communication medium
- Signal interference
- Limited bandwidth
- Security requirements

**Advantages:**

- No physical cables required.
- Supports mobility.
- Easy network expansion.
- Useful in remote locations.

**Limitations:**

- Signal interference.
- Security risks.
- Limited coverage.
- Signal attenuation.
- Limited frequency spectrum.

## **2.2 Different Generations of Wireless Networks**

| Generation | Technology        | Main Features                                |
| ---------- | ----------------- | -------------------------------------------- |
| 1G         | AMPS, NMT         | Analog voice communication                   |
| 2G         | GSM, IS-95        | Digital voice and SMS                        |
| 2.5G       | GPRS              | Packet-based data                            |
| 2.75G      | EDGE              | Improved data speed                          |
| 3G         | UMTS, WCDMA       | Mobile internet and video calling            |
| 4G         | LTE, LTE-Advanced | High-speed IP broadband                      |
| 5G         | 5G NR             | High-speed connectivity, IoT and low latency |

**Remember:**

- 1G = Analog
- 2G = Digital
- 3G = Mobile Internet
- 4G = High-speed Internet
- 5G = Enhanced broadband and IoT

**Important full forms:**

| Term  | Full Form                                  |
| ----- | ------------------------------------------ |
| GSM   | Global System for Mobile Communications    |
| GPRS  | General Packet Radio Service               |
| EDGE  | Enhanced Data Rates for GSM Evolution      |
| UMTS  | Universal Mobile Telecommunications System |
| WCDMA | Wideband Code Division Multiple Access     |
| LTE   | Long-Term Evolution                        |
| NR    | New Radio                                  |

## **2.3 Characteristics of the Wireless Medium**

Wireless signals travel through open space using electromagnetic waves.

Important characteristics:

| Characteristic       | Explanation                                        |
| -------------------- | -------------------------------------------------- |
| Attenuation          | Reduction in signal strength with distance         |
| Multipath            | Signal reaches receiver through multiple paths     |
| Fading               | Variation in received signal strength              |
| Interference         | Disturbance caused by unwanted signals             |
| Noise                | Unwanted electrical or electromagnetic disturbance |
| Doppler Effect       | Frequency change due to relative movement          |
| Limited Bandwidth    | Limited available frequency spectrum               |
| Mobility             | Communication while moving                         |
| Time-varying Channel | Channel conditions change with time                |

**Important point:** Wireless communication is affected by the surrounding environment, movement, obstacles and interference.

# **3. Radio Propagation Mechanisms**

Radio propagation describes how radio waves travel from the transmitter to the receiver.

There are three major propagation mechanisms.

## **3.1 Reflection**

**Definition:** Reflection occurs when radio waves strike a large surface and bounce back or change their direction.

Examples:

- Buildings
- Walls
- Metal surfaces
- Ground

**Remember:** Reflection = Bouncing.

## **3.2 Diffraction**

**Definition:** Diffraction occurs when radio waves bend around the edges of obstacles and reach areas where direct signals are blocked.

Example: Mobile signals reaching a person standing behind a building.

**Remember:** Diffraction = Bending.

## **3.3 Scattering**

**Definition:** Scattering occurs when radio waves strike small objects or rough surfaces and spread in multiple directions.

Examples:

- Trees
- Leaves
- Poles
- Rough surfaces

**Remember:** Scattering = Spreading.

### **Comparison**

| Reflection                 | Diffraction             | Scattering                          |
| -------------------------- | ----------------------- | ----------------------------------- |
| Waves bounce from surfaces | Waves bend around edges | Waves spread in multiple directions |
| Large surfaces             | Obstacle edges          | Small objects or rough surfaces     |
| Building walls             | Building corners        | Trees and leaves                    |

**Important:** All three mechanisms can contribute to multipath propagation.

# **4. Path Loss Modelling**

## **4.1 Path Loss**

**Definition:** Path Loss is the reduction in signal power as a radio wave travels from the transmitter to the receiver.

It generally increases with distance.

Example: Wi-Fi signal strength decreases when we move away from the router.

### **General Path Loss Model**

![alt text](image-25.png)

## **4.2 Free Space Propagation Model**

**Definition:** This model calculates received signal power when a signal travels directly from transmitter to receiver without obstacles.

It assumes a clear Line of Sight (LOS).

### **Friis Transmission Equation**

![alt text](image-26.png)

### **Free Space Path Loss**

![alt text](image-27.png)

## **4.3 Two-Ray Ground Reflection Model**

**Definition:** The Two-Ray Ground Reflection Model considers two paths through which a signal reaches the receiver:

1. Direct path.
2. Ground-reflected path.

### **Received Power Formula**

For the large-distance approximation:
![alt text](image-28.png)


**Important:** The large-distance two-ray approximation is generally used beyond the crossover distance.

## **4.4 Shadowing**

**Definition:** Shadowing is the variation in received signal strength caused by large obstacles such as buildings, hills and trees.

It is also commonly associated with slow fading.

### **Log-Normal Shadowing Model**
![alt text](image-29.png)

**Remember:**

- Path Loss = Reduction in signal power with distance.
- Shadowing = Signal variation due to large obstacles.

# **5. Signal Coverage**

**Definition:** Signal Coverage is the geographical area within which a wireless transmitter provides a usable signal to receiving devices.

### **Factors Affecting Signal Coverage**

1. Transmission power.
2. Antenna height.
3. Antenna gain and direction.
4. Frequency.
5. Obstacles.
6. Distance.
7. Interference.

### **Coverage Area Formula**

For an ideal circular coverage area:
![alt text](image-30.png)
# **6. Effect of Multipath and Doppler**

## **6.1 Multipath Propagation**

**Definition:** Multipath propagation occurs when a transmitted signal reaches the receiver through multiple paths due to reflection, diffraction and scattering.

### **Effects**

- Signals reach the receiver at different times.
- Signal strength may increase or decrease.
- Causes fading.
- May cause interference.
- Can produce data errors.

## **6.2 Small-Scale Fading**

**Definition:** Small-scale fading refers to rapid changes in received signal strength over a short distance or period of time.

### **Types of Small-Scale Fading**

**A. Based on Time Variation**

| Fast Fading                            | Slow Fading                       |
| -------------------------------------- | --------------------------------- |
| Signal changes rapidly                 | Signal changes gradually          |
| Related to Doppler spread              | Commonly related to shadowing     |
| Caused by multipath and rapid movement | Caused by large obstacles         |
| Example: Moving at high speed          | Example: Moving behind a building |

**B. Based on Frequency Selectivity**

| Flat Fading                                          | Frequency Selective Fading                           |
| ---------------------------------------------------- | ---------------------------------------------------- |
| All frequencies are affected approximately equally   | Different frequencies are affected differently       |
| Signal bandwidth is smaller than coherence bandwidth | Signal bandwidth is greater than coherence bandwidth |
| ISI is generally negligible                          | ISI may occur                                        |
| Signal shape is generally preserved                  | Signal distortion may occur                          |

## **6.3 Doppler Shift**

**Definition:** Doppler Shift is the change in received signal frequency due to relative movement between the transmitter and receiver.

- Moving towards transmitter → Frequency increases.
- Moving away from transmitter → Frequency decreases.

### **Formula**

![alt text](image-31.png)

## **6.4 Doppler Spread**

**Definition:** Doppler Spread is the range of different Doppler frequencies present in the received signal due to movement and multipath propagation.

For an ideal isotropic scattering environment:

![alt text](image-32.png)

**Remember:**

- Doppler Shift = Change in frequency.
- Doppler Spread = Range of Doppler frequencies.

## **6.5 Coherence Bandwidth**

**Definition:** Coherence Bandwidth is the range of frequencies over which a wireless channel behaves approximately the same way.

It mainly depends on multipath delay spread.
![alt text](image-33.png)
Where:

![alt text](image-34.png)

**Relationship:**

High Delay Spread → Low Coherence Bandwidth.

## **6.6 Coherence Time**

**Definition:** Coherence Time is the time duration over which the wireless channel remains approximately unchanged.

It mainly depends on Doppler Spread.
![alt text](image-35.png)

**Relationship:**

High Doppler Spread → Low Coherence Time.

### **Coherence Bandwidth vs Coherence Time**

| Coherence Bandwidth                   | Coherence Time                   |
| ------------------------------------- | -------------------------------- |
| Frequency-related parameter           | Time-related parameter           |
| Depends on delay spread               | Depends on Doppler spread        |
| Measured in Hz                        | Measured in seconds              |
| Related to frequency-selective fading | Related to time-selective fading |

# **7. Channel Measurement Techniques**

## **Definition**

Channel Measurement is the process of measuring and studying how a wireless channel affects a transmitted signal.

### **Purpose**

1. Measure received signal strength.
2. Identify multipath propagation.
3. Measure delay spread.
4. Study fading and Doppler effects.
5. Understand signal coverage.
6. Help design reliable wireless networks.

### **Important Techniques**

**1. Narrowband Measurement**

- Uses a narrow frequency range.
- Mainly measures received signal strength.
- Useful for studying signal fading.
- Example: Measuring mobile network signal strength at different locations.

**2. Wideband Measurement**

- Uses a wider frequency range.
- Helps identify multipath components and signal delays.
- Useful for studying delay spread and frequency-selective fading.

**3. Channel Sounding**

Channel sounding is a technique used to measure wireless channel characteristics.

It helps determine:

- Multipath components.
- Signal delays.
- Received signal strength.
- Channel impulse response.

### **Time Domain vs Frequency Domain Measurement**

| Time Domain                         | Frequency Domain                               |
| ----------------------------------- | ---------------------------------------------- |
| Studies signal behaviour with time  | Studies channel behaviour across frequencies   |
| Helps identify signal delays        | Helps identify frequency response              |
| Useful for delay spread measurement | Useful for frequency-selective fading analysis |

### **Equipment Used**

- Signal Generator
- Spectrum Analyzer
- Oscilloscope
- Network Analyzer
- Transmitter and Receiver
- Antennas

# **8. Channel Modelling Techniques**

## **Definition**

Channel Modelling is the process of creating a mathematical or theoretical representation of a wireless channel to predict how it affects transmitted signals.

### **Need for Channel Modelling**

1. Predict received signal strength.
2. Estimate signal coverage.
3. Analyse fading.
4. Plan mobile network infrastructure.
5. Design reliable wireless systems.
6. Evaluate network performance.

### **Types of Channel Modelling**

**1. Empirical Channel Modelling**

- Based on actual measurements and experiments.
- Uses collected real-world data to create mathematical models.
- Useful for predicting signal behaviour in similar environments.

Examples:

- Okumura Model.
- Hata Model.
- COST-231 Hata Model.

**2. Deterministic Channel Modelling**

- Based on physical properties of the environment.
- Considers buildings, obstacles, antennas and propagation paths.
- Uses mathematical calculations and simulations.

Examples:

- Ray Tracing Model.
- Free Space Propagation Model.
- Two-Ray Ground Reflection Model.

**3. Statistical Channel Modelling**

- Uses probability and statistical methods.
- Represents random variations in wireless signals.
- Useful for studying multipath fading.

Examples:

- Rayleigh Fading Model.
- Rician Fading Model.

### **Comparison**

| Empirical              | Deterministic                 | Statistical                 |
| ---------------------- | ----------------------------- | --------------------------- |
| Based on measurements  | Based on physical environment | Based on probability        |
| Uses experimental data | Uses physical details         | Uses statistical properties |
| Hata, Okumura          | Ray Tracing                   | Rayleigh, Rician            |

**Remember:**

- Empirical = Measurements.
- Deterministic = Physical environment.
- Statistical = Probability.

# **9. Important Formulas – Formula Sheet**

These formulas are important for quick revision and numerical problems.

![alt text](image-24.png)

**Important formula conditions:**

1. FSPL formula with 32.44 requires frequency in MHz and distance in km.
2. The Two-Ray received power formula is a large-distance approximation.
3. Doppler Spread formula shown above assumes ideal isotropic scattering.
4. Coherence Bandwidth and Coherence Time formulas are approximate relationships.

# **10. Important Differences for Examinations**

These comparisons are useful for short-answer and long-answer questions.

### **1. Reflection vs Diffraction vs Scattering**

| Reflection     | Diffraction    | Scattering                       |
| -------------- | -------------- | -------------------------------- |
| Bouncing       | Bending        | Spreading                        |
| Large surfaces | Obstacle edges | Small objects and rough surfaces |

### **2. Path Loss vs Shadowing**

| Path Loss                                             | Shadowing                                         |
| ----------------------------------------------------- | ------------------------------------------------- |
| Reduction in signal power with distance               | Signal variation due to obstacles                 |
| Generally follows an average distance-dependent trend | Causes random variations around average path loss |
| Occurs even in free space                             | Caused by environmental obstruction               |

### **3. Free Space vs Two-Ray Model**

| Free Space                              | Two-Ray                                                     |
| --------------------------------------- | ----------------------------------------------------------- |
| One direct path                         | Direct and reflected paths                                  |
| No ground reflection                    | Considers ground reflection                                 |
| Received power decreases as \\(1/d^2\\) | At large distances, received power decreases as \\(1/d^4\\) |

### **4. Multipath Propagation vs Small-Scale Fading**

| Multipath Propagation                            | Small-Scale Fading                      |
| ------------------------------------------------ | --------------------------------------- |
| Multiple signal paths                            | Rapid signal variations                 |
| Caused by reflection, diffraction and scattering | Caused mainly by multipath and movement |
| Describes signal propagation                     | Describes signal variations             |

### **5. Doppler Shift vs Doppler Spread**

| Doppler Shift                  | Doppler Spread                           |
| ------------------------------ | ---------------------------------------- |
| Change in received frequency   | Range of Doppler frequencies             |
| Can occur for a single path    | Generally associated with multiple paths |
| Depends on speed and direction | Depends on range of Doppler shifts       |

# **11. Important University Questions**

The following questions are suggested based on the official Module I syllabus and the concepts covered. They are **important practice questions, not verified previous-year questions**.

## **A. Long Answer Questions (7–10 Marks)**

1. Explain wireless networks. Discuss their characteristics, advantages and limitations.
2. Explain the different generations of wireless communication from 1G to 5G.
3. Explain the characteristics of the wireless medium in detail.
4. Explain the three radio propagation mechanisms: Reflection, Diffraction and Scattering with diagrams.
5. Explain the Free Space Propagation Model and derive the Friis Transmission Equation.
6. Explain the Two-Ray Ground Reflection Model with a suitable diagram and formula.
7. Explain Path Loss and Shadowing. Discuss their effects on wireless communication.
8. Explain Multipath Propagation and Small-Scale Fading with their types.
9. Explain Doppler Shift and Doppler Spread. Discuss their effects on wireless communication.
10. Explain Coherence Bandwidth and Coherence Time with their formulas.
11. Explain different channel measurement techniques.
12. Explain empirical, deterministic and statistical channel modelling techniques.

## **B. Short Answer Questions (2–5 Marks)**

1. Define wireless network.
2. What is WPAN, WLAN, WMAN and WWAN?
3. Differentiate between 2G and 3G.
4. What is signal attenuation?
5. Define multipath propagation.
6. What is reflection?
7. Define diffraction and scattering.
8. What is Line of Sight (LOS)?
9. Define Free Space Path Loss.
10. What is shadowing?
11. Define small-scale fading.
12. Differentiate between fast fading and slow fading.
13. What is flat fading?
14. Define frequency-selective fading.
15. What is Doppler Shift?
16. Define Doppler Spread.
17. What is Coherence Bandwidth?
18. Define Coherence Time.
19. What is channel sounding?
20. Differentiate between narrowband and wideband measurement.
21. What is Rayleigh fading?
22. What is Rician fading?
23. Define channel modelling.
24. What is an empirical channel model?

# **12. Important Numericals for Practice**

Focus on understanding these numerical types.

| No. | Topic                | What to Calculate                                              |
| --- | -------------------- | -------------------------------------------------------------- |
| 1   | Free Space Path Loss | Calculate FSPL using frequency and distance                    |
| 2   | Friis Equation       | Calculate received signal power                                |
| 3   | Two-Ray Model        | Calculate received power                                       |
| 4   | Crossover Distance   | Calculate crossover distance using antenna heights             |
| 5   | Coverage Area        | Calculate area using coverage radius                           |
| 6   | Path Loss            | Calculate path loss using reference distance and exponent      |
| 7   | Doppler Shift        | Calculate frequency shift using velocity and carrier frequency |
| 8   | Doppler Spread       | Calculate Doppler Spread                                       |
| 9   | Coherence Bandwidth  | Calculate using RMS delay spread                               |
| 10  | Coherence Time       | Calculate using Doppler Spread                                 |

# **13. Last-Minute Revision Sheet**

Read these points before entering the examination hall.

1. Wireless networks communicate using electromagnetic waves without physical cables.
2. 1G uses analog communication, while 2G introduced digital communication.
3. 3G introduced improved mobile internet and multimedia services.
4. 4G provides high-speed mobile broadband.
5. 5G supports enhanced broadband, low-latency services and massive IoT connectivity.
6. Reflection means bouncing of radio waves.
7. Diffraction means bending of radio waves around obstacles.
8. Scattering means spreading of radio waves in multiple directions.
9. Path Loss means reduction in signal power with distance.
10. Shadowing occurs due to large obstacles.
11. Free Space Model assumes direct LOS communication without obstacles.
12. Two-Ray Model considers direct and ground-reflected signals.
13. Multipath means signals reach the receiver through multiple paths.
14. Small-Scale Fading means rapid changes in received signal strength over a short distance or time.
15. Fast Fading occurs rapidly; Slow Fading occurs gradually.
16. Flat Fading affects all frequency components approximately equally.
17. Frequency Selective Fading affects different frequency components differently.
18. Doppler Shift is the change in received signal frequency due to relative movement.
19. Doppler Spread is the range of Doppler frequencies.
20. Coherence Bandwidth depends mainly on delay spread.
21. Coherence Time depends mainly on Doppler Spread.
22. Narrowband measurement is useful for measuring received signal strength.
23. Wideband measurement helps study multipath and delay spread.
24. Empirical modelling uses measurements.
25. Deterministic modelling uses physical environment details.
26. Statistical modelling uses probability.

# **14. Module I Preparation Checklist**

Use this checklist to track your preparation.

- Introduction to Wireless Networks
- Different Generations of Wireless Networks
- Characteristics of the Wireless Medium
- Reflection, Diffraction and Scattering
- Free Space Propagation Model
- Two-Ray Ground Reflection Model
- Path Loss and Shadowing
- Signal Coverage
- Multipath Propagation
- Small-Scale Fading
- Doppler Shift and Doppler Spread
- Coherence Bandwidth and Coherence Time
- Channel Measurement Techniques
- Channel Modelling Techniques
- Important Questions
- Numerical Practice

**End of Module I – Revision Notes**

*Study tip:* Give extra attention to Radio Propagation Mechanisms, Path Loss Models, Multipath and Doppler, and Channel Measurement and Modelling. These topics contain several definitions, comparisons, diagrams and formulas that are useful for university examinations.

**This is your consolidated Module I revision content.** You can copy the entire response directly into a single `Module_1_Revision.md` file in VS Code.