out of scope of this documentation.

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