# Dependencies Installation
This library is dependent of LibCoap library and Protocol buffers library. It is necessary to install them before using this library. 

### Prerequisites
Please install following applications to build and install coappbrpc.
```bash
sudo apt-get install cmake build-essential dh-autoreconf python python-pip
```

## LibCoAP library
Libcoap library is used to handle CoAP protocol in application layer in support with UDP in transport layer. More about Libcoap can be learnt from [libcoap.net](www.libcoap.net) and github repo of [libcoap](https://github.com/obgm/libcoap).
In this library, libcoap version 2 is used.
```
sudo apt-get install pkg-config
git clone https://github.com/obgm/libcoap.git
cd libcoap
./autogen.sh
./configure --disable-doxygen --disable-manpages
make
sudo make install
sudo ldconfig /usr/local/lib
```
## Protocol Buffers
Protocol buffer which is also known as Protobuf, developed by Google, is a binary format for serialization of data between various services. According to various test performed by various sources, protobuf is considered 6 times faster than the widely used JSON. Comparing to XML, it is simpler, faster, smaller and more maintainable. Protobuf has more data types like enumeration and methods which is very helpful to create a RPC. More about protobuf can be learnt from [github repo](https://github.com/protocolbuffers/protobuf). Protobuf can be easily installed in ubuntu OS in the following ways.

```
sudo apt-get install libprotobuf-dev protobuf-compiler
```

