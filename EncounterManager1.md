An [encounter manager](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPEncounterManager.html) wraps a peer or more precisely - a [connection handler](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPConnectionHandler.html). It keeps track of running connections, kills idle connection and can be tell about running encounters and when peers connected.

The following code is taken from unit test connectAliceAndBobWithEncounterManager_Preferred in [ConnectPeers](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/test/java/howto/ConnectPeers.java).

```java
// peer alice in its role as connection handler
ASAPConnectionHandler alice = new ASAPPeerFS(TestConstants.ALICE_ID, aliceFolder, formats);

// create an encounter manager for peer alice
ASAPEncounterManager aliceEncounterManager = new ASAPEncounterManagerImpl(alice);

InputStream is; 
OutputStream os;
// lets assume a connection is established
//..

// create stream pair object
StreamPair newStreamPair = StreamPairImpl.getStreamPair(is, os);

// ask manager to handle new connection / encouter
aliceEncounterManager.handleEncounter(newStreamPair, EncounterConnectionType.INTERNET);
```
First, both streams are put into a [StreamPair](http://sharksystem.net/asap/javadoc/net/sharksystem/utils/streams/StreamPair.html) object. Stream pairs store
* Input- and OutputStream (mandatory)
* communications partners address (optional)
* a session id (optional)

In our example, only both streams are set. An encounter manager must be told what connection class it is dealing with, see [EncounterConnectionType](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/EncounterConnectionType.html). Default is UNKNOWN. Alternatives are INTERNET, ONION, ASAP_HUB and AD_HOC_LAYER_2_NETWORK). We chose INTERNET in our example. TCP runs over IP.

# prevent idle connections
Encounter Manager would now ask its peer (more precisely: its ASAPConnectionHandler) to handle that connection. It also keeps track of all running session. It closes idle connections. ASAPPeer would realize a connection break down and release all related resource.

There is a default for the maximum idle time which can be overwritten by using an alternative constructor, e.g.

```java 
ASAPEncounterManager aliceEncounterManager = new ASAPEncounterManagerImpl(alice, 100);
```
100 milliseconds is the maximum idle time now.

# prevent flickering
