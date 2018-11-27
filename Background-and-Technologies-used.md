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


## Remote Procedure Call (RPC)

RPC stands for Remote Procedure Call. Generally used in distributed computing system, it is a program that can execute subroutine(functions) in different address space of computer that might be in a shared network. The execution of remote procedures takes places with abstrac-tion as if the remote calls were made local.  Generally remote calls can be distinguished as it will be slower than that of local calls.

RPC is a form of Inter-process communication where different processes can have different ad-dress spaces. If physical address is same for both client and server, they will have different ad-dress spaces for different process.

### Basic Mechanism of RPC

Taking ONC RPC as reference, RPC is implementation of client server model. The operations are usually synchronous which means requests for program should wait till response from the remote are returned. 
Basically, a program which calls a subroutine is called Caller. 
A subroutine or procedure which is called by caller is called Callee.
Client is a program which requests a connection to and receives response from a server.
Where as Server accepts connection from and provide various services to clients.
 

![RPC general](http://i67.tinypic.com/33c4sbk.jpg)

 Caller must prepare any input parameters to be passed to the Server and somehow pass its data to the remote host which will execute the RPC. Transport protocols like TCP and UDP is used to transport them between client and server. In local procedure calls, the target address is simply a machine address on the local processor but with RPC, the target procedure has a machine address combined with a network address. The Server receives and operates on any input parameters and passes the result back to the caller. Caller program receives the RPC result and continues execution displaying results.

## Protocol Buffers as Interface Definition language
For this project, Google's protocol Buffers is used as Interface Definition Language(IDL) for following reasons:
In case of internal services, structured formats like Google’s Protocol buffer is considered as efficient than human-readable JSON.
* Protocol buffers is binary encoding format that allows to specify a schema for data using a specific language.
* Schemas are good for consistency, although crafting a data model should be done care-fully,
* Strict prototyping: it guarantees type safety & prevents syntax error by checking sche-ma-violations.
* Backward Compatibility
* Easy language operability: auto generates getters and setters for the fields
* Extensibility and validations
* Less Boiler Code
* Provisions for Service Generations and in build support for RPC 

But there are some drawbacks of Protocol buffers too like

* Native format protocol buffers are not human readable
* Not good for storing purposes like saving a text document or database dump
* There is no provision for random access reads.
* It generates dedicated parsing and serialization code for every message type and this code tends to be enormous.

# Why UDP over TCP?

UDP transport is connectionless and is better than TCP if the application using it has following characteristics.
* If the procedure calls are idempotent i.e. the same procedure can be executed multiple times without any changes or effect like reading a block of data is idempotent where are creating a file is not.
* If the  size of arguments and results is smaller than UDP packet sizes of 8K bytes
* If the server is required to handle numerous clients as many as several hundreds be-cause UDP doesn’t retain any information of client state. Whereas TCP holds state in-formation of each open client connection and limits its available resources.

      TCP transport is connection-oriented and is better than UDP if the application using it has following characteristics.
* Application needs a reliable underlying transport
* If the procedures are non-idempotent.
* If the sizes of arguments or results exceeds 8K bytes.

## CoAP used as UDP protocol
### Features of CoAP Protocol
Some of the important features of CoAP protocol are as follows:
* Open IETF Standard (RFC 7252)
* Compact 4-byte Header
* UDP SMS Support
* DTLS security ( confidentiality, integrity, and availability(CIA)under UDP --- SSL) (RFC 6347)
* Asynchronous message exchanges
* Build-in Discovery
* Group Communication using COAP (RFC-7390) Multicasting
* Constrained RESTful Environments CoRE (RFC 6690)
* Application layer protocol for constrained embedded devices
* Low power wireless sensor networks with lossy network, needed to control remotely through internet
* Identifies devices using universal resource identifier(URI)
* Devices can be manipulated by HTTP style methods GET, PUT, POST, DELETE

### Messaging Model of COAP
*** Confirmable CON ***: For each request to server, ACK with same request Id is sent back from server.
*** Non-confirmable NON ***: This can be used for request for which ACK is not required, may reply with RST when cannot process request and Message id is present for duplicate identification

### Message Format
Header is of 4-byte, encoded in binary format. Header is followed by variable length token value(0-8 bytes long).Token value followed by TLV format options and then there is payload.





