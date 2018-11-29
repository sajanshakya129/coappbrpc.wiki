## Reference projects
### gPRC
	gRPC stands for Google Remote Procedure Call (gRPC) developed by Google is a general purpose RPC system  which is free and open-source. It uses HTTP2 as application layer transport protocol. Study of various entities of GRPC was done and preliminarily the focus was made to replace transport protocol from HTTP2 to CoAP. But the code-base for gRPC was huge to study and due to time limit of internship period it was decided to create own simpler RPC with CoAP as protocol putting gRPC as reference project. The example given by gRPC is similar to the ex-ample of this library. 

Link: [https://grpc.io/](https://grpc.io/)

### Libpbrpc
	This is open project in GitHub created by user named “Madwyn”. It was closest project found on the internet that used protocol buffers as IDL and exploited services features of proto-col buffers to create own RPC. Though it was incomplete, didn’t consists implementation of any transport protocol and consisted only server side of implementation, the code was easier and simpler to understand taking consideration the time constrained.

[Github Link : https://github.com/madwyn/libpbrpc](https://github.com/madwyn/libpbrpc)

### Pbrpc
This is open project in GitHub, also created by “Madwyn”. This is an example project to demon-strate Libpbrpc. It uses HTTP protocol with the help of mongoose library for transportation of data. This project was also helpful to check the implementation of RPC.
[Github Link : https://github.com/madwyn/pbrpc](https://github.com/madwyn/pbrpc)

