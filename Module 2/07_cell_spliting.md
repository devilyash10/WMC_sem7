

# **Module II – Elements of Cellular Radio System Design**

## **1. Cell Splitting**

### **1. Definition**

Cell splitting is a technique used in cellular systems to increase network capacity by dividing a large cell into smaller cells.

When the number of mobile users increases in a particular area, the existing cell may not have enough channels to serve everyone. To solve this problem, the large cell is divided into smaller cells, each served by its own base station.

![alt text](image-17.png)

### **2. Working of Cell Splitting**

Cell splitting works through the following steps:

1. **Identify congested cells:** The network identifies cells where traffic demand is higher than the available capacity.
2. **Divide the cell:** The large cell is divided into multiple smaller cells.
3. **Install new base stations:** Additional base stations are installed to serve the smaller cells.
4. **Reduce transmission power:** The transmission power of base stations is adjusted because smaller cells require less coverage.
5. **Reuse frequencies:** Frequency channels are reused in the newly created cells according to the frequency reuse plan.

### **3. Example**

Suppose a large cell has 100 available channels and serves a crowded area.

When the cell becomes congested, it can be divided into four smaller cells. If each smaller cell is assigned 100 channels through an appropriate frequency reuse plan, the total channel availability within that geographical area can increase.

*Note: This is an illustrative example. Actual capacity depends on the frequency reuse plan and interference constraints.*

### **4. Advantages of Cell Splitting**

1. **Increases Capacity:** More users can communicate simultaneously.
2. **Improves Frequency Reuse:** Smaller cells allow frequencies to be reused over shorter geographical distances, subject to interference limits.
3. **Better Coverage:** Additional base stations can improve signal availability in crowded locations.
4. **Supports High Traffic:** It is useful in urban areas, shopping malls and business districts.

### **5. Disadvantages of Cell Splitting**

1. **Higher Cost:** Additional base stations and equipment are required.
2. **Complex Network Management:** More cells require better coordination.
3. **Increased Handoffs:** Mobile users may move between smaller cells more frequently.
4. **Planning Complexity:** Frequency allocation and interference management become more difficult.

### **6. Where is Cell Splitting Used?**

Cell splitting is mainly used in:

- Highly populated urban areas.
- Shopping malls and commercial areas.
- Railway stations and airports.
- Areas with increasing mobile traffic.

**Hinglish Summary:** Cell splitting ka matlab ek bade cell ko multiple chhote cells mein divide karna hai. Jab kisi area mein users zyada ho jaate hain aur available channels insufficient hote hain, tab additional base stations laga kar smaller cells banaye jaate hain. Isse network capacity increase hoti hai, lekin installation cost aur handoffs bhi badhte hain.

## **2. Consideration of the Components of Cellular Systems**

### **1. Introduction**

A cellular system consists of several components that work together to provide wireless communication.

While designing a cellular system, each component must be considered carefully to ensure proper coverage, capacity, signal quality and mobility.

The major components are:

![alt text](image-18.png)

### **2. Major Components**

**1. Mobile Station (MS)**

- It is the mobile device used by subscribers.
- It sends and receives voice and data signals through radio waves.
- It communicates with the nearest base station.
- It contains a SIM card or other subscriber identity mechanism, depending on the technology.

**2. Base Transceiver Station (BTS)**

- It provides radio communication between mobile stations and the network.
- It contains antennas and radio transmission equipment.
- It handles transmission and reception of radio signals within a cell.
- Its location and antenna height affect cell coverage.

**3. Base Station Controller (BSC)**

- It controls multiple BTSs in traditional GSM architecture.
- It manages radio resources and channel allocation.
- It helps manage handoffs between base stations under its control.
- It controls the transmission power of mobile stations and base stations.

**4. Mobile Switching Centre (MSC)**

- It is responsible for switching calls between mobile users and other networks.
- It manages call setup and call termination.
- It supports mobility management and handoff coordination.
- It connects cellular networks to external telephone networks.

**5. Home Location Register (HLR)**

- It is a database that stores permanent subscriber information.
- It contains subscriber identity and service details.
- It helps the network identify and authenticate subscribers.

**6. Visitor Location Register (VLR)**

- It temporarily stores information about subscribers currently visiting an MSC area.
- It helps provide services to roaming users.
- It reduces the need to repeatedly access the HLR for subscriber information.

**7. Public Switched Telephone Network (PSTN)**

- It is the traditional landline telephone network.
- It allows mobile users to communicate with landline users.
- It is connected to the cellular network through switching equipment.

### **3. Working Together of These Components**

Consider a mobile user making a call to a landline phone.

1. The mobile station sends a call request to the BTS.
2. The BTS forwards the request to the BSC.
3. The BSC forwards it to the MSC.
4. The MSC checks subscriber information using the required network databases.
5. The MSC connects the call to the PSTN.
6. The landline user receives the call, and communication begins.

![alt text](image-19.png)

### **4. Important Considerations While Designing These Components**

| Component      | Important design consideration                            |
| -------------- | --------------------------------------------------------- |
| Mobile Station | Battery power, signal reception and transmission          |
| BTS            | Location, antenna height, coverage and transmission power |
| BSC            | Efficient radio resource and handoff management           |
| MSC            | Call processing and switching capacity                    |
| HLR/VLR        | Accurate subscriber and location information              |
| PSTN           | Reliable connectivity with external networks              |

### **Hinglish Summary**

Cellular system ke different components milkar communication provide karte hain.

- **MS:** User ka mobile phone.
- **BTS:** Mobile aur network ke beech radio communication.
- **BSC:** Multiple BTS ko control karta hai.
- **MSC:** Calls ko switch aur connect karta hai.
- **HLR:** Permanent subscriber information store karta hai.
- **VLR:** Temporary visitor information store karta hai.
- **PSTN:** Traditional landline telephone network.

In components ki proper planning se network ki coverage, capacity aur reliability improve hoti hai.

## **Important Exam Questions**

1. What is cell splitting? Explain its working with a neat diagram.
2. Explain the advantages and disadvantages of cell splitting.
3. Explain the major components of a cellular system with a block diagram.
4. Describe the functions of BTS, BSC and MSC.
5. Differentiate between HLR and VLR.

**Exam preparation tip:** Cell splitting ka diagram aur cellular system components ka architecture diagram zaroor practise karna. Dono topics diagram-based questions ke liye important hain.