# Single connection
The simplest thinkable ASAP application supports only single connection at given moment in time. In other word: The ASAP peer inside the application is ask to deal only with at most one connection.

That's good for unit tests. It is - unfortunately - reality in some mobile phone Bluetooth environments. We come back later to this point.

Let's talk about test support first.

## Test support
Testing is crucial. This framework offers a specific test class to support ASAP unit tests.

```java
package net.sharksystem.asap.apps.testsupport;

...
public class ASAPTestPeerFS extends ASAPPeerFS {..}
```

[ASAPTestPeerFS](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/apps/testsupport/ASAPTestPeerFS.html) _is an_ ASAPPeer with some additional methods. 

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