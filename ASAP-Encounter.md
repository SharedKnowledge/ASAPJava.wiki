ASAP Peers require a point-to-point connection to run an ASAP session. ASAP is a layer 3 protocol. The point-to-point connection must be provided from outside the framework. The project [ASAPAndroid ](https://github.com/SharedKnowledge/ASAPAndroid) deals with this task on Android. 

An **ASAP encounter** is created by handing over two stream to an ASAP Peer.

```java
InputStream is = // from somewhere else;
OutputStream os = // from somewhere else;
asapPeer.handleConnection(is, os);
```
