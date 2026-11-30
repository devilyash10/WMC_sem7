# **Module III – Cell Coverage for Signal and Traffic**

## **Topic 7: Antenna Heights and Signal Coverage Cells**

### **1. Introduction**

In a cellular communication system, antenna height plays an important role in determining the coverage area of a cell.

The height of the transmitting antenna (Base Station antenna) and receiving antenna (Mobile Station antenna) affects how far radio signals can travel and how effectively they reach mobile users.

Generally, a higher base station antenna can provide wider coverage, provided there are no major obstructions or other propagation limitations.

## **2. Antenna Heights**

Antenna height refers to the vertical distance of an antenna from the ground or surrounding terrain.

There are two important antenna heights in cellular communication:

**1. Base Station Antenna Height (**\\(h_b\\)**)**

- It is the height of the transmitting antenna installed at the cell site.
- It is generally installed on towers or rooftops.
- Greater height can improve line-of-sight coverage and reduce obstruction from buildings and trees.

**2. Mobile Station Antenna Height (**\(h_m\)**)**

- It is the height of the receiving antenna on the mobile device.
- It is generally much smaller than the base station antenna height.
- It affects the received signal strength and radio propagation.

![alt text](image-7.png)

## **3. Effect of Antenna Height on Signal Coverage**

Antenna height affects the coverage area in the following ways:

1. **Increased Coverage:** Increasing base station antenna height can help radio signals reach farther distances.
2. **Reduced Obstruction:** Higher antennas can overcome some obstacles such as buildings and trees.
3. **Improved Line of Sight:** Greater antenna height increases the possibility of a clear propagation path.
4. **Better Signal Reception:** Suitable antenna heights can improve received signal strength.
5. **Interference Consideration:** Excessively high antennas may allow signals to reach distant cells, potentially increasing co-channel interference.

## **4. Signal Coverage Cells**

A signal coverage cell is the geographical area in which a particular base station provides sufficient radio signal strength for mobile communication.

The size of a cell depends on several factors:

- Base station antenna height.
- Transmitted power.
- Antenna gain and direction.
- Operating frequency.
- Terrain and surrounding buildings.
- Receiver sensitivity.

![alt text](image-8.png)

### **Types of Signal Coverage Cells**

| Cell Type | Coverage                           |
| --------- | ---------------------------------- |
| Macrocell | Large geographical area            |
| Microcell | Smaller urban or street-level area |
| Picocell  | Small indoor or localized area     |
| Femtocell | Very small area, such as a home    |

## **5. Radio Horizon and Antenna Height**

The radio horizon is the maximum distance over which two antennas can maintain a direct line-of-sight path, assuming unobstructed terrain.

For standard atmospheric refraction, an approximate radio-horizon formula is:

\[ d=4.12(\sqrt{h_b}+\sqrt{h_m}) \]

Where:

- \(d\) = Radio horizon in kilometres.
- \(h_b\) = Base station antenna height in metres.
- \(h_m\) = Mobile antenna height in metres.

**Example:**

Suppose:

- Base station antenna height = 50 m.
- Mobile antenna height = 2 m.

\[ d=4.12(\sqrt{50}+\sqrt{2}) \]

\[ d=4.12(7.07+1.41) \]

\[ \boxed{d\approx34.95\text{ km}} \]

This is an approximate radio-horizon distance, not a guarantee of usable cellular coverage. Actual coverage may be considerably smaller because of path loss, interference and obstacles.

## **6. Relationship Between Antenna Height and Cell Coverage**

- Increasing base station antenna height generally increases the potential coverage area.
- Lower antenna heights are useful for smaller cells in crowded urban areas.
- Higher antennas are commonly used for wider coverage in rural areas.
- Proper antenna height selection helps balance coverage, capacity and interference.

### **Hinglish Summary**

- Antenna height cellular network ki coverage ko affect karti hai.
- \(h_b\) = Base station antenna height.
- \(h_m\) = Mobile station antenna height.
- Higher tower se generally signal zyada distance tak pahunch sakta hai.
- Lekin excessive height se distant cells mein interference bhi increase ho sakta hai.
- Radio horizon calculate karne ka formula:

\[ d=4.12(\sqrt{h_b}+\sqrt{h_m}) \]

### **Important Exam Questions**

1. Explain the effect of antenna height on cellular signal coverage.
2. Differentiate between base station and mobile station antenna heights.
3. What is radio horizon? Explain its formula with a numerical example.
4. Explain the factors affecting the size of a signal coverage cell.

**Exam tip:** Antenna height ke effects aur radio-horizon formula particularly important hain. Numerical question aaye toh heights metres mein use karna aur distance kilometres mein express karna.