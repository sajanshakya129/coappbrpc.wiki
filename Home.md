# CoAP-PB-RPC Library Wiki 
Constrained Application protocol- Protocol Buffers- Remote Procedure call 

This library was created as a part of research and development to study and implement RPC for constrained IoT devices running over constrained networks. There exists various kinds of implementations of RPC which are optimised and designed or constrained devices. But they use TCP as their transport protocol. When compared to UDP, TCP is slower with larger header size. Hence, the objective of this research project is to find a way to implement RPC using UDP protocol, which would be smaller in size, and faster than RPC using TCP.

RPC, stands for Remote procedure call, is a way of communication among the distributed system between processes in which procedure calling is an abstraction as if the procedure is being called in local system. The two system interchanging data can be on the same system or different system connected in network.

CoAP (Constrained Application Protocol) is used as UDP transport protocol for this RPC and Google’s protocol buffer is used as Interface definition language (IDL).


