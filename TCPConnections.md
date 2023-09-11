We need two things to happen to set up a TCP connection:

* One process provides an open TCP port (SocketServer in Java). There is usually a thread running in an applications that waits for new connection attempts.
* Another process connects to this port (Socket in Java).

It is not even complicated to program this be your own. You can also use our classes which we needed to implement our test peer. Let's have a look into a code example.

(A full and working example can be found in unit test connectAliceAndBob_2 in [ConnectPeers](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/test/java/howto/ConnectPeers.java).) 

## Provide a TCP port
```java
// create a peer (not even a test peer)
ASAPConnectionHandler alicePeerFS = new ASAPPeerFS(TestConstants.ALICE_ID, aliceFolder, formats);

// get port number - in tests we create a new one for each unit test.
int portNumber = TestHelper.getPortNumber();

// that listener will call its peer if a new connection was establised
StreamPairCreatedListenerImpl aliceStreamPairCreatedListener = new StreamPairCreatedListenerImpl(alice);
// see explanations below.
SocketFactory socketFactory = new SocketFactory(portNumber, aliceStreamPairCreatedListener);
// start it
Thread socketFactoryThread = new Thread(socketFactory);
socketFactoryThread.start();
```
[SocketFactory](http://sharksystem.net/asap/javadoc/net/sharksystem/utils/tcp/SocketFactory.html) makes the trick. It better runs in a thread. 
It creates a TCP server socket and waits to accept connection requests. Each new connection is notified to the [StreamPairCreatedListener](http://sharksystem.net/asap/javadoc/net/sharksystem/utils/tcp/StreamPairCreatedListener.html). In out case, ```aliceStreamPairCreatedListener``` will ask peer ```alice``` to handle the newly established connection.

Now, we have a peer that provides an open TCP port. We need a callee.

## Connect to a TCP port
That' straightforward. We open a socket (on ```Bob```side) connect to the ```Alice```port. This open connection is handle be peer ```bob```.
```java
// peer as connection handler
ASAPConnectionHandler bob = new ASAPPeerFS(TestConstants.BOB_ID, bobFolder, formats);
// create a connection 
// remote peer address comes most likely from user input
// real apps should define a well-known port
Socket socket = new Socket(addressRemotePeer, portNumber);

bob.handleConnection(socket.getInputStream(), socket.getOutputStream());
```
Real applications can work like that. There are specifics to deal with when it comes to protocols other than TCP. But there are open issues of even on this generic level.

## Open Issues
* Applications cannot create an infinite number of connections. Even the number of TCP connections are limited in a JVM. We will hardly struggle with that limit, though. There are Bluetooth environment in which just a single connection can be maintained. That's a problem and their is a solution.

ASAP peers synchronize the chunks storages during an encounter. This might take some time but is is save to say that users would describe that time as within a bkink of an eye. We can close a connection, setup an connection to another peer and re-establish the first connection later.

We need means to [close idle connections](.IdleConnections).

* Applications using short range protocols will quite soon face two nerving effects:

** dasdas


Using TCP as communication protocol is difficult. The little supported that is provided is hopefully nice but hardly necessary. But we ignored some issues which can sooner or later up in a real infrastructure. Just to name two:
* We call of those issues _flickering_. Especially in wireless ad-hoc networks connections break down and re-establishment alternates annoyingly quickly when they reach the perimeter communication range.
* Network connections can be a rare resource. In some environments, a device can only establish a single connection on a given protocol. It would be very helpful to close such _idle connections_. ASAP peers cannot create and will never close a connection, though.

Our [EncounterManager](./EncounterManager1) helps.