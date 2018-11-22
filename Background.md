# Background
## Internet of Things and its future
Internet of Things (IoT) is built up out of uniquely identifiable and addressable objects, which is growing up rapidly and around 50 billion constrained devices are estimated to be connected to internet within next decade. Scaling IoT has two aspects: increasing number of inexpensive connected devices and limiting the characteristic of each nodes and network connected to make them economically and physically viable to scale up. With the evolve of IPv6 addressing, huge number of addresses that can be used for IoT devices is of size 2¬128 compared to IPv4 addresses number of 232. The size of IoT devices, whether it is physical size, memory size or computing power has been decreasing. Considering this fact, there is a need to develop a solution to easily access these devices.

## Constrained Networks and Constrained Network Devices
Constrained Network Devices are small devices with limited CPU, limited memory and limited power resources or working on batteries. These devices, “constrained nodes” can be a part of a constrained network which has various traits like unreliable lossy channels, limited unpredictable bandwidth and dynamic topologies. Normally these networks can contain a base station or controlling server, with higher computational and communication resources, able to support the interaction between traditional networks and constrained devices. 

Constrained nodes/devices have following constraints on
* Maximum code complexity (ROM/Flash)
* Size of state and buffer (RAM)
* Amount of computation feasibility in a period (Processing power)
* Available power
* User interface and accessibility in deployment

Constrained Networks has following characteristics

* Low achievable bit-rate/throughput or limited duty cycles
* High packet loss
* High variability of packet loss (various delivery rates)
* High asymmetric link characteristics
* Larger packet loss due to fragmentation in data link layer
* Limits on reach ability time (considering wake up time, power Off time, communication time of each device)
* Lack of advanced services like IP multicast

Low-Power and Lossy Network (LLN) is a constrained network composed of embedded devices with limited power memory and processing resources. It is either connected using IEEE 802.15.4 which defines the operation of low-rate wireless personal area (LR-WPANs), or low Power Wi-Fi or Bluetooth Low Energy (BLE). It exhibits considerable loss on physical layer, significant variability for delivery and short-term unreliability but consist medium level of stability.

Based on Random Access Memory (RAM) and Flash memory. Constrained devices can be divided into three types:

1. Class 0 : RAM < 10 KB, FLASH < 100 KB, sensors like devices, May not be capable to communicate directly to internet,Uses larger devices like proxy servers, gateways to communicate to internet, pre-configured with small data set, Less secure and cannot be managed comprehensively

2. Class 1: RAM ~10KB, FLASH ~100KB, Cannot use HTTP, TLS, XML but Can use COAP over UDP

3. Class 2: RAM ~50KB, FLASH ~250KB, Less constrained and supports most protocols used by notebooks and servers
 

Based on power, Constrained devices are of two types:
1.	**Power Affluent nodes**: It uses regular recharged power sources
2.	**Power constrained Nodes**: It uses batteries primarily, or harvested energy like solar and wind.

Sustainable Power(Ps) is average power available for devices when functioning and Total Energy(Et) is total electrical energy available before the energy sources is exhausted.

According to limitation of energy provide there are 4 types of devices
1.	**E9 (No limitation)**: No energy limitation throughout life of device
2.	**E2 (Lifetime Energy Limited)**: Total energy available in usable lifetime and Devices are discarded after exhaustion of battery energy
3.	**E1 (Period Energy-Limited)**: Energy limited for certain period like solar powered devices with limited energy in night, rechargeable battery powered
4.	**E0 (Event energy limited)**: Energy limited for specific event like energy harvesting light switch

Based on Power Management Constrained Devices are of three types:
1.	**Always-On(P9)**-Generally they are power friendly hardware always on and Connected to Network. Cooling might be required for these devices.
2.	**Normally-Off(P0)**- Generally these devices are switched off for longer period and reconnects to network when it wakes up. Minimum effort to connect the devices to network is needed.
3.	**Low Power(P1)**-Such devices need to communicate relatively frequently. Hence there is requirement for minimizing of energy for waking up and for communication frequency.




