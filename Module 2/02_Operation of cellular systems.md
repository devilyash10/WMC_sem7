# **Module II – Topic 2: Operation of Cellular Systems**

## **1. Introduction**

A cellular system is a mobile communication system in which a large geographical area is divided into smaller regions called **cells**. Each cell is served by a Base Station (BS), which provides wireless communication to mobile users within that cell.

The main purpose of a cellular system is to provide continuous communication while allowing users to move from one location to another.

**Example:** When we make a phone call while travelling in a car, the cellular network maintains the connection even when we move from one cell to another.

## **2. Basic Components Involved in Cellular System Operation**

The operation of a cellular system mainly involves the following components:

[Diagram Of Basic Cellular System Cellular Javatpoint](https://images.openai.com/static-rsc-4/3m67B5Iy7d0rF_xXc1fGyWwIE9u4ruvkP5ux0but1QNGpwvnlnbnYjCnvPD9MOiraikONrgOgxZGoIWXa09zRgyMb9_M_TWUVTQp00bgUveFGoVq9PzkpJcUXjgV0vN32E7PFQGOjXaL6iVhvqS26aQWhzhZ3tvzUHne3aBBWWs?purpose=inline)

[pomijeewsschematic.z14.web.core.windows.net](https://pomijeewsschematic.z14.web.core.windows.net/diagram-of-basic-cellular-system.html?utm_source=chatgpt.com)

1. **Mobile Station (MS):** The mobile phone or device used by the subscriber to make and receive calls.
2. **Base Station (BS):** Communicates wirelessly with mobile stations within its cell. It sends and receives radio signals.
3. **Base Station Controller (BSC):** Controls multiple base stations and manages radio resources, such as channel allocation and handoff (in 2G GSM architecture).
4. **Mobile Switching Centre (MSC):** Performs call switching, connects calls between mobile users and other networks, and manages mobility-related functions.
5. **Public Switched Telephone Network (PSTN):** Traditional telephone network used to connect cellular users with landline users.

*Note: The exact network architecture varies across generations. For example, 4G LTE uses an evolved packet core rather than the traditional MSC-based circuit-switched architecture.*

## **3. Working / Operation of a Cellular System**

The operation of a cellular system can be understood through the following steps.

![alt text](image-3.png)
**Step 1: Mobile Station Initialization**

When a mobile phone is switched on, it searches for available cellular networks and selects a suitable base station.

**Step 2: Registration**

The mobile station registers itself with the network. The network identifies the subscriber and keeps track of the mobile device's location.

**Step 3: Call Initiation**

When a user makes a call, the mobile station sends a call request to the nearest base station through a radio channel.

**Step 4: Call Processing**

The base station forwards the request to the switching system through the controller. The MSC checks the subscriber information and establishes the connection with the destination.

**Step 5: Communication**

After the connection is established, voice or data is transmitted between the two users through the cellular network.

**Step 6: Call Termination**

When either user disconnects the call, the network releases the allocated radio channels and other resources.

## **4. Important Operations Performed by a Cellular System**

Apart from establishing calls, a cellular system performs several important operations.

### **A. Frequency Reuse**

Frequency reuse is one of the most important features of a cellular system.

- The total geographical area is divided into small cells.
- Each cell is assigned a set of radio frequencies.
- The same frequencies can be reused in different cells that are sufficiently separated.
- This increases the capacity of the cellular network without requiring additional spectrum.

[PPT - Chapter 5 PowerPoint Presentation, free download - ID:1548268](https://images.openai.com/static-rsc-4/NcFxDqw0ppPDk2-L_3rToBLUKGVvAsUdbU2jA9mA5ceM8m-EwnhpB3Y-N255XuYdGnursx3h2Vd3t1cwf8nes7dSgRPk7blvRnYe07TIixNkIESCxlydWZwVjaZusvyKnbSWRrTA0Wo9NtmhMAQxwLJ3jg9LUDfIzqDq0FLhEy8?purpose=inline)

[slideserve.com](https://www.slideserve.com/micah/chapter-5-powerpoint-ppt-presentation?utm_source=chatgpt.com)

**Example:** If one cell uses frequency group A, another sufficiently distant cell can also use group A without causing unacceptable interference.

### **B. Handoff (Handover)**

Handoff is the process of transferring an ongoing call or data session from one cell to another when a mobile user moves from one cell to another.

**Working:**

1. A mobile user moves away from the current base station.
2. The signal strength from the current base station decreases.
3. The network identifies a better serving base station.
4. The connection is transferred to the new base station.
5. Communication continues without requiring the user to reconnect manually.

![alt text](image-4.png)

**Example:** While travelling in a car and talking on the phone, the network changes the serving tower as you move. This process is called handoff.

### **C. Roaming**

Roaming allows a mobile subscriber to use cellular services outside their home network's coverage area, provided a compatible visited network has a roaming agreement.

**Example:** An Indian mobile subscriber travelling to another country may use a local partner network through international roaming.

### **D. Power Control**

Power control is used to adjust the transmission power of mobile stations and base stations.

- It helps reduce unnecessary interference.
- It saves battery power in mobile devices.
- It improves overall network performance.

### **E. Channel Assignment**

Channel assignment is the process of allocating available radio channels to mobile users.

Channels may be assigned using different strategies:

- **Fixed Channel Assignment (FCA):** Each cell is permanently assigned a fixed set of channels.
- **Dynamic Channel Assignment (DCA):** Channels are allocated according to current traffic demand and availability.
- **Hybrid Channel Assignment (HCA):** Combines fixed and dynamic channel assignment.

## **5. Summary of Cellular System Operations**

| Operation          | Purpose                                   |
| ------------------ | ----------------------------------------- |
| Frequency Reuse    | Increases network capacity                |
| Handoff            | Maintains calls during movement           |
| Roaming            | Provides service outside the home network |
| Power Control      | Reduces interference and saves battery    |
| Channel Assignment | Allocates channels to mobile users        |
| Registration       | Identifies and tracks mobile subscribers  |

## **6. Advantages of Cellular System Operation**

1. **Large Coverage:** A large geographical area can be covered using multiple cells.
2. **High Capacity:** Frequency reuse allows many users to communicate simultaneously.
3. **Mobility:** Users can communicate while moving.
4. **Efficient Spectrum Utilization:** The same frequencies can be reused in different cells.
5. **Continuous Connectivity:** Handoff helps maintain communication while moving between cells.

## **Hinglish Summary**

- Cellular system mein poore area ko chhote-chhote cells mein divide kiya jata hai.
- Har cell mein ek Base Station hota hai jo mobile users se communicate karta hai.
- Mobile phone pehle network ko search karta hai aur register hota hai.
- Call karne par signal BS ke through switching system tak jata hai, jo destination se connection establish karta hai.
- **Frequency Reuse:** Same frequency ko sufficiently distant cells mein dobara use karna.
- **Handoff:** Ek tower se doosre tower par ongoing call transfer karna.
- **Roaming:** Apne home network ke coverage area ke bahar doosre compatible network ka use karna.
- **Power Control:** Signal transmission power ko control karna.
- **Channel Assignment:** Users ko available radio channels allocate karna.

## **Important Exam Questions**

1. Explain the operation of a cellular system with a neat diagram.
2. Explain the different components involved in the operation of a cellular system.
3. What is frequency reuse? Explain its importance in cellular systems.
4. Define handoff. Explain the handoff process with a diagram.
5. Explain roaming and power control in cellular systems.
6. Explain different channel assignment strategies: FCA, DCA and HCA.

**Exam tip:** For a 7–10 mark answer, focus on the basic block diagram, step-by-step working, frequency reuse, handoff and channel assignment. These points cover the core of this topic.