# Real app support
Real applications have - in most cases - two jobs to do on a network level: 

* Offer other parties a way to set up a connection. 
* Create a connection usually triggered by user input.

Solutions for those two jobs can become a quite complex, e.g. when it comes to scatternets. This core framework does not deal with those specifics but offers some help.
A little TCP support is included, though. We discuss a simple example first. You should read it even it is not the recommended approach. 

This example presumably helps to understand our EncounterManager which is frankly the only and strongly recommended way to implement a stable ASAP app.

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
[SocketFactory](http://sharksystem.net/asap/javadoc/net/sharksystem/utils/tcp/SocketFactory.html) is meant to run in a thread. 
It creates a TCP server socket and accepts connection requests. [StreamPairCreatedListener](http://sharksystem.net/asap/javadoc/net/sharksystem/utils/tcp/StreamPairCreatedListener.html) ```aliceStreamPairCreatedListener``` is called whenever a new connection was established.

Here is the StreamPairCreatedListener implementation from our example.

```java
private class StreamPairCreatedListenerImpl implements StreamPairCreatedListener {
    private final ASAPConnectionHandler connectionHandler;
    StreamPairCreatedListenerImpl(ASAPConnectionHandler connectionHandler) {
         this.connectionHandler = connectionHandler;
    }
    @Override
    public void streamPairCreated(StreamPair streamPair) {
        try {
             this.connectionHandler.handleConnection(
                  streamPair.getInputStream(), 
                  streamPair.getOutputStream());
        } catch (IOException | ASAPException e) {
             Log.writeLog(this, "problems handling connection: " + e.getLocalizedMessage());
        }
    }
}
```
It's a slim implementation. Each new connection is send to the peer to handle it (```handleConnection```)

Connecting to an open TCP port does not require any further support.
```java
private class StreamPairCreatedListenerImpl implements StreamPairCreatedListener {
    private final ASAPConnectionHandler connectionHandler;
    StreamPairCreatedListenerImpl(ASAPConnectionHandler connectionHandler) {
         this.connectionHandler = connectionHandler;
    }
    @Override
    public void streamPairCreated(StreamPair streamPair) {
        try {
             this.connectionHandler.handleConnection(
                  streamPair.getInputStream(), 
                  streamPair.getOutputStream());
        } catch (IOException | ASAPException e) {
             Log.writeLog(this, "problems handling connection: " + e.getLocalizedMessage());
        }
    }
}
```

