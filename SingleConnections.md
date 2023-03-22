# Single connection
The simplest thinkable ASAP application supports only single connection at given moment in time. In other word: The ASAP peer inside the application is ask to deal only with at most one connection.

That's good for unit tests. It is - unfortunately - reality in some mobile phone Bluetooth environments. We come back later to this point.

Let's talk about [test support](#test-support) first and [real application support](#real-app-support) later.

## Test support
Testing is crucial. This framework offers a specific test class to support ASAP unit tests.

```java
package net.sharksystem.asap.apps.testsupport;

...
public class ASAPTestPeerFS extends ASAPPeerFS {..}
```

[ASAPTestPeerFS](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/apps/testsupport/ASAPTestPeerFS.html) _is an_ ASAPPeer with some additional methods. Here comes some code which can and is used as template for dozens of tests. This was taken from 
[Point2Point2Test2](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/test/java/net/sharksystem/asap/peer/Point2Point2Test2.java). Have look.

```java
ASAPTestPeerFS aliceSimplePeer = new ASAPTestPeerFS(aliceID, aliceDirectory, formats);
ASAPTestPeerFS bobSimplePeer = new ASAPTestPeerFS(bobID, bobDirectory, formats);

// do something before an encounter
// ...
aliceSimplePeer.startEncounter(TestHelper.getPortNumber(), bobSimplePeer);
// do something during an encounter
// ...

// give both peers some time to run their applications
Thread.sleep(100);

// check for expected results
// ...
aliceSimplePeer.stopEncounter(bobSimplePeer);
```
Two peer are created. They store their data with a filesystem and require an id, a directory and supported formats. 

Method ```startEncounter``` requires a port number and a peer object. Now, A TCP connection (using ```localhost``` as IP address) is created. This _local loop_ TCP connection has got two stream pairs on each side. ```aliceSimplePeer``` is asked to handle that connection from on side and ```bobSimplePeer``` from the other side. Connection estasblishment is hidden from developer implementing a test. [You can have a look, though](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/main/java/net/sharksystem/asap/apps/testsupport/ASAPTestPeerFS.java).

Actually, that's not even a fake. Both peers run an ASAP encounter over a real TCP connection. That connection runs in the same process, though. That can be a challenge. We discovered race conditions which are very unlikely in a real environment where peers run on different machines. Data round-trip time is extremely small.

```stopEncounter``` closes that TCP connection. The ASAP session is over. This approach works fine and is recommended for functional unit tests. It will not work in real applications. 

Real distributed applications hardly run in the same process. Maybe cloud apps do but that's far out of scope of this documentation.

## Real app support
Real applications have - in most cases - two jobs to do on a network level: 

* Offer other parties a way to set up a connection. 
* Create a connection usually triggered by user input.

Solutions for those two jobs can become a quite complex, e.g. when it comes to scatternets. This core framework does not deal with those specifics but offers some help.

TCP support is included, though. We discuss the single connection example first. Please, read the following section with care. It is a way but not the recommended one. This will explained directly afterwards. 

We think, discussing this simple approach helps to understand the more complex one. Let's go.

A full and working example can be found in unit test connectAliceAndBob_2 in [ConnectPeers](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/test/java/howto/ConnectPeers.java). 

```java
// create a peer that can and should be used in a real app
ASAPPeerFS alicePeerFS = new ASAPPeerFS(TestConstants.ALICE_ID, aliceFolder, formats);

// we need to offer an open TCP port to connect to

// get port number: choose a fixed _well-known_ port number in a real app!
int portNumber = TestHelper.getPortNumber();

StreamPairCreatedListenerImpl aliceStreamPairCreatedListener = new StreamPairCreatedListenerImpl(alice);
SocketFactory socketFactory = new SocketFactory(portNumber, aliceStreamPairCreatedListener);
Thread socketFactoryThread = new Thread(socketFactory);
socketFactoryThread.start();
```

[SocketFactory](http://sharksystem.net/asap/javadoc/net/sharksystem/utils/tcp/SocketFactory.html)