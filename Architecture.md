## Data flow diagram of RPC System

### Level 0 DFD of RPC system
![DFD0](http://i68.tinypic.com/j9pppf.jpg)

### Level 1 DFD of RPC system
![DFD1](http://i64.tinypic.com/i235ah.jpg)

## Architecture of CoAP-PB-RPC library

![Modules of coappbrpc](http://i68.tinypic.com/24qrasp.jpg)

* **ServiceManager.h** has definition for initialization of rpc, handling function for rpc, and registering Services.
* **Config.h** contains version no for verification purposes so that server and client is using same version of CoAP-PB-RPC library
* **RpcService.h** has definition of services, addMethod, getMethod, isExistMethod.
* **ControllerRPC.h** method to handle reset, cancel, notify (on success, failure, cancelled)
* **RpcMethod.h** has definition of method object that is used in RPC.
* **HandleService.h** this file is used to access handle register Service of ServiceManager.h and handle services.
* **RPCServer.h** handles Coap server side implementation. It has func-tion to start/stop server, initiate and register server. It has CoAP re-sources defined to handle CoAP POST requests and registers callback return handlers defined in the same file.
* **CoapCommon.h** it has function to resolve IP address which is used by both client and server.
* **RpcClient.h** has sets client parameters to be sent to CoAP server from client side. This is where methodType POST is redefined and “rpc” Interface Name is defined as a macro.
* **CoapClient.h** has definition to handle coap client, create context and send request using CoAP protocol.

## Activity Diagrams
![Client Request Activity Diagram](http://i64.tinypic.com/auavxw.jpg)
![Server Initiation and Service Registration](http://i68.tinypic.com/2hhk30n.jpg)
![Server Handling Request](http://i63.tinypic.com/2hea4qq.jpg)
![Client Response Handling](http://i66.tinypic.com/14klj7p.jpg)
