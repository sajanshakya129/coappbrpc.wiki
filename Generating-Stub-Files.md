Coappbrpc.sh command is used to generate stubs required for the RPC. The process to generate stub files is shown in the diagram below.
![Client Request Activity diagram](http://i65.tinypic.com/s2wp6s.jpg)

To Generate stubs, you must execute following command

`coappbrpc.sh <custom.proto>`

Custom Proto file- This is a protocol buffer file, must be created by user to define services, request and response parameters which fed into protoc compiler will produce <filenam>.pb.cc and <filename>.pb.h where <filename> is the name of the proto file itself.

CoappbrpcPlugin.py- This file is a plugin written in python which is fed to protoc compiler. With the help of this plugin, protobuf compiler will convert proto file in JSON data structure in filenamed "protofile.json".

ClientStubTemplate.cc and ClientStubTemplate.h are template files written with the help of Python Cog library that uses protofile.json file to create ClientStub.cc and Clientstub.h respectively.




