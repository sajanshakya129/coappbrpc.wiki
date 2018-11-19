# Dependencies and installing them
This library is dependent of LibCoap library and Protocol buffers library. It is necessary to install them before using this library. 

## LibCoAP library
Libcoap library is used to handle CoAP protocol in application layer in support with UDP in transport layer. More about Libcoap can be learnt from [libcoap.net](www.libcoap.net) and github repo of [libcoap](https://github.com/obgm/libcoap).
In this library, libcoap version 2 is used.
`sudo apt-get install pkg-config
 git clone https://github.com/obgm/libcoap.git
 cd libcoap
 ./autogen.sh
 ./configure --disable-doxygen --disable-manpages
 make
 sudo make install
 sudo ldconfig /usr/local/lib
`
