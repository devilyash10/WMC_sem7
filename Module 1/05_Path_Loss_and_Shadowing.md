# **Path Loss and Shadowing**

## **1. Path Loss**

### **Definition**

Path Loss is the reduction in signal power as a radio wave travels from the transmitter to the receiver.

As the distance between transmitter and receiver increases, the received signal power generally decreases.

**Example:** When we move away from a Wi-Fi router, its signal strength becomes weaker.

### **Causes of Path Loss**

1. **Distance:** Signal power decreases as the distance increases.
2. **Reflection:** Signals reflect from buildings and other surfaces.
3. **Diffraction:** Signals bend around obstacles.
4. **Scattering:** Signals spread in different directions due to small objects.
5. **Absorption:** Some signal energy is absorbed by walls, trees, and other materials.

### **Path Loss Formula**

The general path loss model is:

![alt text](image-9.png)

**Important:**

- In free space, \\(n=2\\).
- In practical environments, \\(n\\) depends on surroundings and is often greater than 2.

## **2. Shadowing**

### **Definition**

Shadowing is the variation in received signal strength caused by large obstacles between the transmitter and receiver.

These obstacles block or weaken radio signals.

**Examples:**

- Buildings
- Hills
- Large trees
- Walls

### **Working of Shadowing**

1. The transmitter sends a radio signal.
2. Large obstacles come in the path of the signal.
3. These obstacles block or weaken the signal.
4. The receiver gets a weaker signal.

[1. introduction to wireless communication | PDF](https://images.openai.com/static-rsc-4/j7-D1rSgRzJYbYvHBjkw0hzUBg8KQG7SQgf8B9bGPy2RKWPB4cefdYic0_4N9-BP-mrgJ_OX83NPFDX_eluTiAXvx23T6io_2WIz42LSY2AQCXLSwDIr0SPkPGfj6QrzYnOwWOfM3Gsobh7sAlZLj10Bl5gm26TyK-22i2LaajY?purpose=inline)

[slideshare.net](https://www.slideshare.net/slideshow/1-introduction-to-wireless-communication-230400811/230400811?utm_source=chatgpt.com)

### **Characteristics of Shadowing**

1. It is caused by large physical obstacles.
2. It causes slow variations in received signal strength.
3. It depends on the surrounding environment.
4. It can reduce wireless network coverage.
5. It is also called **slow fading** in the traditional large-scale propagation classification.

### **Log-Normal Shadowing Model**

Shadowing is commonly represented using a log-normal model.

![alt text](image-8.png)

The shadowing component is modelled as a normally distributed random variable in dB, which corresponds to a log-normal variation in linear signal power.

## **3. Difference Between Path Loss and Shadowing**

| Path Loss                                               | Shadowing                                              |
| ------------------------------------------------------- | ------------------------------------------------------ |
| Reduction in signal power with distance.                | Signal variation due to large obstacles.               |
| Mainly depends on distance and propagation environment. | Depends on obstacles and surroundings.                 |
| Generally follows a predictable average trend.          | Causes random variations around the average path loss. |
| Occurs even in free space.                              | Caused by environmental obstruction.                   |
| Example: Moving away from a tower.                      | Example: A building blocking the signal.               |

## **4. Hinglish Explanation**

**Path Loss:** Jab transmitter aur receiver ke beech distance badhta hai, toh signal ki power kam hoti jaati hai. Isse path loss kehte hain.

**Shadowing:** Jab transmitter aur receiver ke beech koi badi building, hill ya tree aa jata hai, toh signal weak ho jata hai. Is effect ko shadowing kehte hain.

Simple difference:

- Path Loss = Distance ki wajah se signal weak hona.
- Shadowing = Obstacles ki wajah se signal weak hona.

## **5. Quick Revision**

| Term                 | Remember                                                    |
| -------------------- | ----------------------------------------------------------- |
| Path Loss            | Reduction in signal power                                   |
| Shadowing            | Signal variation due to large obstacles                     |
| Path Loss Exponent   | Represents how quickly signal power decreases with distance |
| Log-Normal Shadowing | Statistical model for shadowing                             |
| Slow Fading          | Traditional classification associated with shadowing        |

**Important formulas:**

![alt text](image-7.png)


**Next topic:** Multipath Propagation and Small-Scale Fading.