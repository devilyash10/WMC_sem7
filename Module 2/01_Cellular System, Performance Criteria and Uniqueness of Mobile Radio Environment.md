# **Module II – Topic 1: Basic Cellular System, Performance Criteria and Uniqueness of Mobile Radio Environment**

## **1. A Basic Cellular System**

### **Introduction**

A **cellular mobile communication system** is a wireless communication system in which a large geographical area is divided into smaller areas called *cells*.

Each cell is served by a fixed station called a **Base Station (BS)**. Mobile users communicate with each other through these base stations.

The main purpose of a cellular system is to provide wireless communication over a large area while efficiently using the available radio frequencies.

**Example:** When we make a phone call using a mobile phone, our phone communicates with a nearby mobile tower (base station), which connects the call to the required destination.

![alt text](image-2.png)

### **Main Components of a Cellular System**

A basic cellular system consists of the following components:

**1. Mobile Station (MS)**

- It is the mobile device used by the subscriber.
- It includes a mobile phone and SIM card.
- It sends and receives voice and data signals through radio waves.
- It communicates with the nearest base station.

**2. Base Station (BS)**

- A base station provides wireless coverage to a particular cell.
- It contains radio transmitters and receivers.
- It communicates directly with mobile stations.
- It forwards information between mobile devices and the mobile network.

**3. Mobile Switching Centre (MSC)**

- MSC is the main switching unit of a cellular network.
- It connects calls between different mobile users.
- It manages call setup, call routing and call termination.
- It also helps manage user mobility and handover.

**4. Public Switched Telephone Network (PSTN)**

- PSTN is the traditional telephone network.
- It connects mobile users with landline telephone users.
- It allows communication between mobile and fixed telephone networks.

### **Working of a Basic Cellular System**

The working of a cellular system can be understood through these steps:

1. A mobile user makes a call using a mobile phone.
2. The mobile phone sends a radio signal to the nearest base station.
3. The base station forwards the call information to the MSC.
4. The MSC identifies the destination and establishes the connection.
5. The call is connected to another mobile user or a landline telephone through the appropriate network.
6. When the call ends, the connection is released.

**GSM architecture - How the cellular network works? | 1G & 2G** 

![alt text](image-20.png)

### **Important Concept: Cells and Frequency Reuse**

- A geographical area is divided into small regions called cells.
- Each cell has its own base station.
- Different radio frequency channels are assigned to nearby cells to reduce interference.
- The same frequencies can be reused in sufficiently separated cells.

This technique is called **Frequency Reuse**.

![alt text](image-21.png)

**Advantages of a Cellular System**

1. Provides wide geographical coverage.
2. Supports a large number of mobile users.
3. Allows frequency reuse, improving spectrum efficiency.
4. Supports mobility while users are moving.
5. Makes efficient use of limited radio frequencies.

## **2. Performance Criteria of a Cellular System**

### **Introduction**

Performance criteria are the important factors used to measure how efficiently and effectively a cellular mobile communication system works.

A good cellular system should provide reliable communication, good voice quality, sufficient capacity and minimum interference.

### **Important Performance Criteria**

**1. Coverage**

- Coverage refers to the geographical area in which a cellular network provides communication services.
- A good cellular system should provide signals over a large area.
- It should also provide coverage in buildings, roads and remote locations.

**2. Capacity**

- Capacity refers to the maximum number of users that can communicate through a cellular system at the same time.
- A good cellular network should support a large number of users without reducing service quality.
- Frequency reuse helps increase system capacity.

**3. Quality of Service (QoS)**

- QoS refers to the overall quality of communication provided by the network.
- It includes voice clarity, data speed, call quality and connection reliability.
- A good system should provide clear voice calls and smooth data transmission.

**4. Grade of Service (GoS)**

- Grade of Service measures the probability that a user cannot obtain a communication channel when required.
- A lower blocking probability means better service availability.
- It is especially important during busy hours.

**5. Interference**

- Interference occurs when unwanted radio signals affect the desired signal.
- It can reduce voice quality and cause call drops.
- A good cellular system should minimize co-channel and adjacent-channel interference.

**6. Handoff Performance**

- Handoff is the process of transferring an ongoing call or data session from one cell to another without disconnecting the communication.
- A good cellular system should perform handoff quickly and smoothly.
- It should minimize call drops during movement.

**7. Security**

- A cellular system should protect user information and communication.
- It should prevent unauthorized access, identity theft and eavesdropping.
- Authentication and encryption are used to improve security.

**8. Cost and Power Efficiency**

- The system should provide communication at an affordable cost.
- Mobile devices and base stations should use power efficiently.
- Efficient spectrum and resource utilization help reduce operating costs.

### **Summary Table**

| Performance criterion | Meaning                                  |
| --------------------- | ---------------------------------------- |
| Coverage              | Area where network service is available  |
| Capacity              | Maximum number of supported users        |
| QoS                   | Overall communication quality            |
| GoS                   | Probability of call blocking             |
| Interference          | Unwanted signals affecting communication |
| Handoff               | Smooth transfer between cells            |
| Security              | Protection of user communication         |
| Efficiency            | Proper use of power and resources        |

## **3. Uniqueness of Mobile Radio Environment**

### **Introduction**

The **mobile radio environment** is different from wired communication because radio signals travel through open space instead of a fixed physical cable.

During transmission, radio signals may be reflected, diffracted or scattered by buildings, vehicles, trees and other objects.

Also, mobile users can move from one location to another, which continuously changes the communication conditions.

These characteristics make mobile radio communication more challenging than wired communication.

![alt text](image-1.png)
### **Important Characteristics of Mobile Radio Environment**

**1. Path Loss**

- Path loss refers to the reduction in signal strength as the distance between the transmitter and receiver increases.
- As a mobile user moves farther away from the base station, the received signal generally becomes weaker.
- This can reduce communication quality.

**2. Multipath Propagation**

- Radio signals may reach the receiver through multiple paths.
- This happens because signals are reflected, diffracted and scattered by surrounding objects.
- Different copies of the same signal may reach the receiver at different times.

**Example:** A signal transmitted from a mobile tower may reach a mobile phone directly and also after reflection from nearby buildings.

![alt text](image.png)

**3. Fading**

- Fading refers to variations in the received signal strength over time or distance.
- It occurs mainly due to multipath propagation and movement of the mobile device.
- It can cause weak signals and communication errors.

**4. Shadowing**

- Shadowing occurs when large objects such as buildings, hills or trees block or weaken radio signals.
- It causes variations in received signal strength over larger distances.
- It can create weak-signal areas even when the mobile user is relatively close to a base station.

**5. Doppler Effect**

- The Doppler effect occurs when there is relative movement between the transmitter and receiver.
- Due to this movement, the received frequency may increase or decrease.
- It can affect signal reception, especially when the mobile user is moving at high speed.

**Example:** A mobile user travelling in a fast-moving vehicle may experience Doppler effects.

**6. Time-Varying Channel**

- The mobile radio channel changes with the movement of the user and surrounding objects.
- Signal strength and propagation conditions may change continuously.
- Therefore, the network must adjust to changing channel conditions.

**7. Interference**

- Interference occurs when unwanted radio signals affect the desired communication signal.
- It may come from other mobile users, nearby cells or other wireless devices.
- It can reduce communication quality and increase errors.

**8. Limited Spectrum**

- Radio frequency spectrum is limited and must be shared among many users.
- Cellular systems use techniques such as frequency reuse to utilize available spectrum efficiently.
- Proper frequency planning is necessary to control interference.

### **Why is Mobile Radio Environment Unique?**

The mobile radio environment is considered unique because:

1. There is no fixed physical path between transmitter and receiver.
2. Radio signals can travel through multiple paths.
3. Signal strength changes with distance and surroundings.
4. Users and surrounding objects may move.
5. The channel conditions change continuously.
6. Interference from other wireless signals can affect communication.

## **Quick Hinglish Summary**

### **1. Basic Cellular System**

Cellular system mein ek bade geographical area ko chhote-chhote areas mein divide kiya jata hai, jinhe **cells** kehte hain.

Har cell mein ek Base Station hota hai, jo mobile phones ke saath communicate karta hai.

Important components:

- MS = Mobile Station (mobile phone).
- BS = Base Station (mobile tower).
- MSC = Mobile Switching Centre (calls ko connect aur manage karta hai).
- PSTN = Traditional telephone network.

**Working:** Mobile Phone → Base Station → MSC → Destination.

### **2. Performance Criteria**

Ye batate hain ki cellular network kitna achha perform kar raha hai.

- Coverage = Network kitne area mein available hai.
- Capacity = Ek time par kitne users network use kar sakte hain.
- QoS = Call aur internet ki quality.
- GoS = Call block hone ki probability.
- Interference = Unwanted signals ki wajah se problem.
- Handoff = Ek cell se doosre cell mein call transfer hona.

### **3. Uniqueness of Mobile Radio Environment**

Mobile communication wired communication se different hota hai kyunki isme signals open air mein travel karte hain.

Is wajah se kuch problems hoti hain:

- Path Loss = Distance badhne par signal weak hona.
- Multipath = Signal ka multiple paths se receiver tak pahunchna.
- Fading = Signal strength ka fluctuate hona.
- Shadowing = Buildings ya hills ke karan signal weak hona.
- Doppler Effect = Movement ke karan received frequency change hona.
- Interference = Doosre signals ke karan communication disturb hona.

**Yaad rakhna:** Mobile radio environment ki sabse important characteristics hain Multipath, Fading, Shadowing, Doppler Effect aur Interference.

## **Important Questions for Exams**

1. Explain the basic cellular mobile communication system with a neat diagram.
2. Explain the main components and working of a cellular system.
3. Discuss the performance criteria of a cellular mobile communication system.
4. Explain the uniqueness of the mobile radio environment.
5. Differentiate between fading and shadowing.
6. Explain the different factors that affect mobile radio communication.

**Exam tip:** For a 7–10 mark answer, prepare the basic cellular system diagram and its four components properly. For the uniqueness question, explain at least six characteristics with examples.

Topic 1 completed