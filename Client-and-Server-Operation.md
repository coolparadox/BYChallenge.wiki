# Requirements

The challenge proposed by Byne is to architect and develop a client / server system. The following requirements apply.

## Client Requirements
- On connection to the server; each client must start a process that increments the value received by server by 1 each 500ms, sending the new value to the server.
- Each client must, within a random time interval between 3 and 5 seconds, request to server a number odd or even, chosen randomly, that will be used as a new incrementation value instead of one.

## Server Requirements
- Server must implement two services: one for returning even numbers, and other for returning odd numbers.
- Server must send a value when it accepts a client connection.
- Server must keep the last value sent to each client. If a same client connects, send this value to it. If there is no registered value, send 0.
- Server must keep a log of all sent messages.

## Overall Requirements
- The numbers must be always within the range 0-99.
- Must use python2 and zeromq.
- An important remark is that our products are targeted at continuous 24/7 usage, with 10 years expected life cycle. Fault tolerance, redundancy and simplicity are paramount.
- Delivery must be done through a git repository of developer's choice. Due date is 02/06/17 at 23:59.

# Architectural Decisions
## Server
Due to the simplicity of the provided services, server is implemented in a single thread for code simplicity and resource economy. In this scheme it handles each incoming request immediately and loops back to listening to the next one, keeping a minimum memory footprint.

## Communication Protocol
The design of communication protocol is meant to be economic and suited to small bandwidth channels. It relies on 0MQ as a trusted, delivery assured, error free transport layer. This way it can be kept simple.

An important feature of the communication protocol is the presence of a protocol version field at the HELLO command. On reply, server fills this field with the version of the protocol it speaks (currently 1). On reception of the reply, clients can (should) then compare it to the version of the protocol they are prepared to deal with, and take appropriate actions when a mismatch is found.

server code tolerancy
client code assertions
automatic turn of counters
REQ-ROUTER for client id
client type
protocol version
redundancy implementation

# Future Potential Developments
## ...