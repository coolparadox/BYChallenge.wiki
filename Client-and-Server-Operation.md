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

## Communication Protocol
The design of communication protocol is meant to be economic and suited to small bandwidth channels. It relies on 0MQ as a trusted, delivery assured, error free transport layer. This way it can be kept simple.

An important feature of the communication protocol is the presence of a protocol version field at the HELLO command. On reply, server fills this field with the version of the protocol it speaks (currently 1). On reception of the reply, clients can (should) then compare it to the version of the protocol they are prepared to deal with, and take appropriate actions when a mismatch is found.

## Server Architecture
Due to the simplicity of the provided services, server is implemented in a single thread for code simplicity and resource economy. In this scheme it handles each incoming request immediately and loops back to listening to the next one, keeping a minimum memory footprint.

A directive that was followed during server development was to be fault tolerant to communication errors, as resilience is an expected trait of servers.

## Client Architecture
Client is implemented as a main thread that checks for queued events, and two other timed threads for implementing the value increment and notifying the need of updating the increment amount, as requested. The main thread is also responsible for communicating with the server, detect its absence and act upon switching communication to a backup server as a simple redundancy mechanism.

The 500ms increment operation implements automatic turn on the working value in order to keep it in the range from 0 to 99 as requested.

Different from server code, client is specifically designed to not be fault tolerant to communication errors with server. Indeed, if a server reply is not understood by a client, it is preferred that the client crashes instead of trying to keep up with a server it doesn't understand. There are several assertions in client code to achieve this behavior.

Clients can be of two types: "odd" and "even". This is chosen on client instantiation, and ultimately tells if the client will use the "odd" or "even" service for requesting a value from the server.

## Identification of Clients

On instantiation, a client receives a textual identification that it embeds to each message it sends to server using 0MQ socket features:
- client uses a REQ socket, and sets the socket identity with client identification.
- server uses a ROUTER socket, that allows it to extract the identity tag of the client on each received message.
- on reply, server tags messages with the intended client identification, causing 0MQ to deliver the reply back to the originating client.

## Redundancy

A simple redundancy mechanism is implemented in clients for switching to a backup server on communication timeout with the primary server. User can choose the timeout value.

When a switch to the backup server happens, it is definitive. A manual restart is required in order the client goes back to use the primary server. The rationale for this behavior is try to minimize the impact that an automatic server switch may cause during intense usage, as the switch operation causes clients to hang for quite a few seconds. This is unavoidable when switching from primary to backup server, but can be postponed for the other direction to a moment users are more prone to do it in the client in order cause less disturbance.

# Wish List
- Unit Testing