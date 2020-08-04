ASAP Peers require a point-to-point connection to run an ASAP session. ASAP is a layer 3 protocol. The point-to-point connection must be provided from outside the framework. The project [ASAPAndroid ](https://github.com/SharedKnowledge/ASAPAndroid) deals with this task on Android. 

An **ASAP encounter** is created by handing over two stream to an ASAP Peer.

```java
InputStream is = // from somewhere else;
OutputStream os = // from somewhere else;
asapPeer.handleConnection(is, os);
```
# ASAP Session
The generic algorithm of an ASAP Session is easy. Details and variants are discussed later. Read ```run``` method of [ASAPPersistentConnection](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/net/sharksystem/asap/protocol/ASAPPersistentConnection.java) if your are interested in the implementation.

1. Each ASAP Engine is asked to increase its era.
2. Each engine engine sends its format with ASAP interest message. 
3. A reader thread is started.
4. The reader thread terminates after it received an ASAP prototol data unit (PDU). An executer thread is launched for processing. It tries to find an ASAP Enginer that supports the received format. Nothing happens if no such engine can be found. Otherwise, the engine takes over an processes the PDU, see details later. Execution thread is finished when the engine has finished its processing.
5. Step 3 is re-entered. Another read thread is created.

Applications can produce message during an ASAP Encounter. Such messages can be transmitted over this open connection. As synchronization is made to ensure that only one thread uses the output stream.

Both, reader and execution thread are observered. The thread is terminated if a maximal time interval is reached. This interval can be set. An ASAP session is terminated if the point-to-point connection is terminated. ASAP does not terminate any connection by its own.
