# Connection Creation
ASAP peers run an ASAP session over an existing connection. That connection is not created by peers but other parts of an ASAP application. Those parts needs to provide Input- and Outputstream.

ASAP can use any networks that provides those streams - which are all known protocols, like Bluetooth, TCP, LoRa just to name a few. Multiple protocols can and should be used in parallel. That's the very idea of ASAP - build most resilient applications using as much communication protocols as possible. 

It makes no sense to connect to peers at the same time over more than one protocol, though. It would a wast of rescource since an ASAP session is rather quick. A peer would not even recognize that is has multiple connection to the same other peer. They would have the same ASAP session over two protocols. Wast of resources.

We decided *not* to make a peer more complex than it already is but to introduce a [EncounterManager](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPEncounterManager.html). It wraps a peer. It keeps track of running ASAP sessions and can decide if a new connection should be established or not.

The following code is taken from unit test connectAliceAndBobWithEncounterManager_Preferred in [ConnectPeers](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/test/java/howto/ConnectPeers.java).

```java
// peer alice in its role as connection handler
ASAPConnectionHandler alice = new ASAPPeerFS(TestConstants.ALICE_ID, aliceFolder, formats);

// create an encounter manager for peer alice
ASAPEncounterManager aliceEncounterManager = new ASAPEncounterManagerImpl(alice);
```
## Scenario
Let's discuss usage of our encounter manager in an example.
![](http://www.sharksystem.net/asap/figures/encounterManagerUsage.png)

There are two peers (Alice and Bob) including their encounter manager. Another entity _BTConnectionProducer_ symbolises a part in an application that can produce Bluetooth connections.

1. Bluetooth adapter on both sides would recognize another device in communication range. Adapters would see at least a device name or even a service description if service discovery is used. (Such details are out of the scope here, though).

2. Both adapter should ask their local encounter manager if they should create an connection.

3. Both would agree since there is no other connection to Alice or Bob _and_ their a previous connection was not dropped within a _cool_ _down_ _period_. (See below).






```java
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

We defined no session id or set a communication partner in our example. TCP runs over IP. We tagged this connection as INTERNET accordingly.  Alternative [connection types](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/EncounterConnectionType.html) are. UNKNOWN (default), ONION, ASAP_HUB and AD_HOC_LAYER_2_NETWORK). This library does not care about a certain label. Your application can, though.

# prevent idle connections
The only thing encounter managers do on their own is stopping idle connections. Idle time is the time in which nothing is transmitted over a connection.
The connection is stopped once a given threshold is reached. There is a default setting but it can be set by using an alternative constructor.

Encounter Manager would now ask its peer (more precisely: its ASAPConnectionHandler) to handle that connection. It also keeps track of all running session. It closes idle connections. ASAPPeer would realize a connection break down and release all related resource.

There is a default for the maximum idle time which can be overwritten by using an alternative constructor, e.g.

```java 
ASAPEncounterManager aliceEncounterManager = new ASAPEncounterManagerImpl(alice, 100);
```
100 milliseconds is the maximum idle time now.

Encounter manager can be used to deal with other issues. This requires a little programming. Not much. Just a few lines.

# prevent flickering
The following situation can e.g. be observed in ad-hoc networks.

Two devices reach communication range, e.g. 10m in Bluetooth. A connection is established, an ASAP session is started. At least one device is mobile and leaves communication range but comes back _quite soon_. What is _quite soon_? We talk about seconds in chat apps. IoT applications might different. If sensor take daily measurements _quite soon_ translates to 23 hours. Other apps might provide data within milliseconds.



