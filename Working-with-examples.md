User needs to create three files: proto file, client file and server file.

The files shown below are example taken from /examples/ping folder of repo.

## Creating Proto File
To create a service for RPC, you need to define the response and request schema along with definition of Service in protofile as shown below.
```c++
syntax = "proto3"; // Denotes that we are using Protocol buffers 3 for compiling

package coappbrpc.api; // Packaging codes under coappbrpc.api namespace

option cc_generic_services = true;// To use protocol buffers services

message PingRequest {  // User defined Request named "PingRequest" with parameter "msg". 
    string msg = 1; // For multiple parameters the numbering is done in increasing format 
    //which is non-repititive or cannot be duplicate.
}

message PingResponse {  // User defined Response named "PingResponse" with parameter "result". 
    string result = 1;
}

service PingService { //User defined Service named "PingService" 
    rpc Ping (PingRequest) returns (PingResponse); //User defined method named "Ping" which takes "PingRequest" as input 
    //and give "PingResponse" as output.
}
```

## Creating Client
```c++
#include <coappbrpc/RpcClient.h> // To Create client you must include this file: coappbrpc/RpcClient.h

#include "ClientStub.h" //including ClientStub.h generated when you run "coappbrpc.sh <protofile>" in command prompt.
#include "rpc_ping.pb.h" //including rpc_ping.pb.h generate when you run "coappbrpc.sh <protofile>" 
//in command prompt. <filename.proto> will generate "filename.pb.h" and "filename.pb.cc"

#include <string>

using ::coappbrpc::RpcClient;  //Must be included in code
using ::coappbrpc::api::PingRequest; //Must be included in code
using ::coappbrpc::api::PingResponse; //Must be included in code
using ::coappbrpc::api::PingService; //Must be included in code
using namespace std;

class PingClient { //Defining Client Class
public:
  string ping(const string &msg) { //Defining method ping where we use RPC call
    
    PingRequest request;
    request.set_msg(msg); //Setting user msg to request. 
    //Note: In set_msg, msg is the parameter that we defined in protofile request.

    PingResponse response;
    stub.Ping(request, &response); // This is where actual RPC call is done.
   //Note: Ping is the method that we defined in protofile.

    return response.result();
  }

private:
    ClientStub stub; //creating instance of Client Stub
};

int main(void) {
  GOOGLE_PROTOBUF_VERIFY_VERSION; //verifiying protocol buffers version
  RpcClient *client = RpcClient::getInstance(); //creating a client instance
  client->setServerAddr("localhost:5683"); //setting up Server address. Default is "localhost:5683". 
  										//Note: must be in format <server_address>:<port_no>
  std::string msg("Hello world"); //defining msg to be sent to Server.
  
  PingClient pclient;
  std::string reply = pclient.ping(msg);
  std::cout << "Ping received: " << reply << std::endl;
}

```

## Creating Server
```c++
#include <coappbrpc/RpcServer.h> //To create server you must include this file: coappbrpc/RpcServer.h
#include "rpc_ping.pb.h" //including rpc_ping.pb.h generate when you run "coappbrpc.sh <protofile>" in command prompt.
						//<filename.proto> will generate "filename.pb.h" and "filename.pb.cc"

using ::coappbrpc::RpcServer; //Must be included in code

namespace coappbrpc {
namespace api {

using ::google::protobuf::Closure; //Must be included in code
using ::google::protobuf::RpcController; //Must be included in code

class PingServiceImpl : public PingService { //User defined class name PingServiceImpl which inherits from PingService class.
public:
  PingServiceImpl(){};

  virtual void Ping(RpcController *controller, const PingRequest *request,
                    PingResponse *response, Closure *done) { 
    //Defining Function named "Ping" which is defined as method in protobuf file. This is where you do 
    //processing and generate result and set result. 
    
    // Do your processing here

    //Setting  result and accessing request parameter "msg".

    response->set_result("I got your message: " + request->msg()); 
  }
};

} // namespace api
} // namespace coappbrpc

int main() {
  RpcServer server; //Creating instance of server
  server.registerService(new ::coappbrpc::api::PingServiceImpl()); //Registering service
  server.runServer(); //running server
  // server.runServer("localhost:5683");// You can run server by providing server_address and port no.
  return 0;
}
```
