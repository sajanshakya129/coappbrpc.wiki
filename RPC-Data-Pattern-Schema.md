## Why protocol buffers chosen as Interface definition Language (IDL)
In case of internal services, structured formats like Google’s Protocol buffer is considered as efficient than human-readable JSON.
Protocol buffers is binary encoding format that allows to specify a schema for data using a specific lan-guage.
* Schemas are good for consistency
  Though crafting a data model should be done carefully,
* Backward Compatibility
* Easy language operability
* Extensibility and validations
* Less Boiler Code
* Service Generations

![Protobuf Schema](http://i65.tinypic.com/15psqia.jpg)

## Message Exchange Schema Definitions

MsgSchema.proto file consists of schema which defines Request and Response data pattern re-quired for the RPC mechanism. 

Request has following fields:

* **version**: String value which specifies the version of the library which should be matched between client and server which is checked for every RPC call before executing.
* **service**: String value that represents the name of service to be used.
* **method**: String value that represents the name of method to be invoked.
* **params**: binary encoded value that holds the parameter values to be used during the in-vocation of the method.
* **id**: integer value that is sent by client and server returns response with the same identification value to correlate context between two objects.

Response has following fields:

* **version**: String value which specifies the version of the library which should be matched be-tween client and server and is checked for every RPC call before executing.
* **result**: Pre-encoded PB value of type bytes which is exist only after successful RPC call. This value must not exists if there is any error while invoking the method. The value of this field is determined by the invoked method on the server.
* **error**:  This value exists only when there exists some error while invoking methods, is of type Error which is defined below.
* **id**: This value must be same as the value of id field of Request, to distinguish the result of particular request. It will exist if request sent has id. If there is error in detecting id in the request object, then its value will be automatically -1.
 

