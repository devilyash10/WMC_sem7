# **Channel Modelling Techniques**

## **1. Introduction**

In wireless communication, a signal travels from a transmitter to a receiver through the wireless channel. During transmission, it may experience path loss, reflection, diffraction, scattering, multipath propagation, and fading.

**Channel Modelling** is the process of creating a mathematical or theoretical representation of a wireless channel to understand and predict how it affects transmitted signals.

In simple words, channel modelling helps us predict how a wireless signal will behave in a particular environment without performing actual measurements every time.

**Example:** Before setting up a mobile communication network in a city, engineers use channel models to estimate signal strength, coverage, and fading.

## **2. Need for Channel Modelling**

Channel modelling is important for the following reasons:

1. **Signal Prediction:** Helps predict the received signal strength.
2. **Network Planning:** Helps decide the location of mobile towers and antennas.
3. **Fading Analysis:** Helps understand signal variations caused by multipath propagation.
4. **Coverage Estimation:** Helps estimate the area covered by a wireless transmitter.
5. **System Design:** Helps design reliable wireless communication systems.
6. **Performance Analysis:** Helps evaluate the performance of a wireless network before actual implementation.

## **3. Types of Channel Modelling Techniques**

Wireless channel modelling is commonly classified into three main techniques.

### **A. Empirical Channel Modelling**

**Definition:** Empirical channel modelling uses actual measurement data and experimental observations to develop mathematical models of wireless propagation.

In this method, engineers collect signal measurements from real environments and use the data to create a model.

**Working:**

1. Signals are transmitted in a particular environment.
2. Received signal strength and other channel properties are measured.
3. Measurements are collected at different locations.
4. Mathematical relationships are developed using the collected data.
5. The model is used to predict signal behaviour in similar environments.

**Examples:**

- Okumura Model
- Hata Model
- COST-231 Hata Model

**Advantages:**

- Based on real-world measurements.
- Useful for predicting signal coverage.
- Suitable for network planning in similar environments.

**Limitation:** Accuracy may decrease when the model is applied to environments different from those used during measurements.

### **B. Deterministic Channel Modelling**

**Definition:** Deterministic channel modelling predicts wireless signal behaviour using the physical properties of the environment.

It considers the location of buildings, obstacles, antennas, and other objects.

**Working:**

1. The physical environment is studied.
2. Locations of transmitters, receivers, and obstacles are identified.
3. Radio propagation mechanisms such as reflection, diffraction, and scattering are considered.
4. Mathematical calculations or simulations are performed.
5. Signal behaviour is predicted.

**Examples:**

- Ray Tracing Model
- Free Space Propagation Model
- Two-Ray Ground Reflection Model

**Advantages:**

- Can provide detailed predictions for a specific environment.
- Considers physical obstacles and propagation paths.
- Useful for detailed wireless network planning.

**Limitation:** Requires detailed information about the environment and can involve complex calculations.

### **C. Statistical Channel Modelling**

**Definition:** Statistical channel modelling uses probability and statistical methods to represent the random variations of wireless signals.

It does not require complete knowledge of the physical environment. Instead, it describes the channel using statistical properties.

**Working:**

1. Signal measurements are collected.
2. Random variations in signal strength and fading are studied.
3. Probability distributions are selected to represent the channel.
4. The model is used to simulate wireless channel behaviour.

**Examples:**

- **Rayleigh Fading Model:** Used when there is no dominant direct line-of-sight signal and multiple reflected signals reach the receiver.
- **Rician Fading Model:** Used when a dominant direct signal exists along with multiple reflected signals.

**Advantages:**

- Useful for analysing multipath fading.
- Helps simulate real wireless channel variations.
- Does not require complete physical details of the environment.

**Limitation:** It may not accurately represent the exact physical environment.

## **4. Comparison of Channel Modelling Techniques**

| Basis               | Empirical                                   | Deterministic                                     | Statistical                        |
| ------------------- | ------------------------------------------- | ------------------------------------------------- | ---------------------------------- |
| Based on            | Real measurements                           | Physical environment                              | Probability and statistics         |
| Main purpose        | Predict signal behaviour from measured data | Calculate signal behaviour using physical details | Represent random signal variations |
| Environment details | Measurement-based                           | Detailed environment information                  | Statistical information            |
| Examples            | Hata, Okumura                               | Ray Tracing, Free Space                           | Rayleigh, Rician                   |
| Complexity          | Generally moderate                          | Often high                                        | Varies with the model              |

## **5. Importance of Rayleigh and Rician Models**

These two models are particularly important in wireless communication.

**Rayleigh Fading Model:**

- Used when there is no dominant direct signal between transmitter and receiver.
- Multiple reflected and scattered signals reach the receiver.
- Commonly used to represent multipath fading in urban environments.

**Rician Fading Model:**

- Used when a dominant direct signal exists along with other reflected signals.
- The direct signal is combined with multiple weaker signals.
- Commonly used in environments with a clear line-of-sight path.

## **6. Hinglish Explanation**

Channel Modelling ka simple meaning hai wireless channel ka mathematical model banana, jisse hum predict kar sakein ki transmitter se receiver tak signal pahunchte waqt kya changes honge.

Iske three main types hain:

**1. Empirical Model:** Real-world measurements lekar model banaya jata hai.

Example: Hata Model.

**2. Deterministic Model:** Buildings, obstacles aur antennas ki actual positions ko consider karke signal behaviour calculate kiya jata hai.

Example: Ray Tracing Model.

**3. Statistical Model:** Probability aur statistics ka use karke signal ke random changes ko represent kiya jata hai.

Example: Rayleigh aur Rician Models.

Yaad rakhne ki trick:

- Empirical = Measurements
- Deterministic = Physical Environment
- Statistical = Probability

## **7. Quick Revision**

| Technique               | Remember                      |
| ----------------------- | ----------------------------- |
| Empirical Modelling     | Based on actual measurements  |
| Deterministic Modelling | Based on physical environment |
| Statistical Modelling   | Based on probability          |
| Hata Model              | Empirical model               |
| Ray Tracing             | Deterministic technique       |
| Rayleigh Model          | Statistical fading model      |
| Rician Model            | Statistical fading model      |

## **8. Conclusion**

Channel modelling techniques are used to represent and predict the behaviour of wireless communication channels. The three main techniques are empirical, deterministic, and statistical modelling. They help engineers analyse signal strength, fading, coverage, and overall wireless network performance.


**Module I – Topic-wise notes are now complete according to the syllabus headings.**

One important distinction: Your RGPV syllabus mentions *Channel Measurement and Modelling Techniques* but does not specify individual models. The examples above are standard supporting concepts for understanding that heading.
