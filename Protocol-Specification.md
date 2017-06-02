This wiki specifies Byne challenge server protocol version 1.

# Considerations

This protocol was designed to be transported over 0MQ sockets. It is assumed that 0MQ:
* takes care of delivery assurance
* supports variable length messages to a great extent
* delivers messages without fragmentation
* has error correction and/or error detection features with automatic recovery

# General Frame Format
It's a byte oriented protocol where the first octet is a command, and the remaining ones are eventual parameters:
```
+---------+------------+
| Command | Parameters |
+---------+------------+
|    1    |     n      |
```
Clients issue a command to the server, which in turns answer a frame containing the same command in the first octet, followed by the answer when appropriate in a variable number of octets.

# Commands

## HELLO (0x00)
This must be issued by client as the first request when it connects to the server.
### Request Parameters
None.
### Reply Parameters
* Protocol version (1 octet): fixed 0x01
* Working value (1 octet): initial working value for client

Clients must check for protocol version compatibility before proceeding communicating with server.

The initial working value is equal to the last value sent by the server to the client (see GET_EVEN and GET_ODD). If this is the first time the client connects to the server instance, the initial working value is zero.

## GET_EVEN (0x01)
Request an even value from server.
### Request Parameters
None.
### Reply Parameters
* Value (1 octet): random even number between 0 and 99

The server remembers that this value was sent to client and will send a copy of it on client reconnection (see HELLO).

## GET_ODD (0x02)
Request an odd value from server.
### Request Parameters
None.
### Reply Parameters
* Value (1 octet): random odd number between 0 and 99

The server remembers that this value was sent to client and will send a copy of it on client reconnection (see HELLO).

## ACCEPT_VALUE (0x03)
Send a value to the server.
### Request Parameters
* Value (1 octet): value
### Reply Parameters
None.
