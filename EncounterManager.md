# Connection Creation
ASAP peers run an ASAP session over an existing connection. That connection is not created by peers but other parts of an ASAP application. Those parts needs to provide Input- and Outputstream.

ASAP can use any networks that provides those streams - which are all known protocols, like Bluetooth, TCP, LoRa just to name a few. Multiple protocols can and should be used in parallel. That's the very idea of ASAP - build most resilient applications using as much communication protocols as possible. 

It makes no sense to connect to peers at the same time over more than one protocol, though. It would a wast of rescource since an ASAP session is rather quick. A peer would not even recognize that is has multiple connection to the same other peer. They would have the same ASAP session over two protocols. Wast of resources.

We decided *not* to make a peer more complex than it already is but to introduce a [EncounterManager](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPEncounterManager.html). It wraps a peer. It keeps track of running ASAP sessions and can decide if a new connection should be established or not.



![test](http://www.sharksystem.net/asap/figures/test.png)

We expect to have more than one point-to-point connection type in a real environment. Android phones support Bluetooth, Wifi-direct but also Internet access via the mobile network. We also work with Long Range Wifi (Lora) modules that allows setting up your own urban wide mobile decentralized ASAP P2P system.

Each protocol type is management by its own software module. We have e.g. a [BluetoothEngine](https://github.com/SharedKnowledge/ASAPAndroid/blob/master/app/src/main/java/net/sharksystem/asap/android/bluetooth/BluetoothEngine.java) in our ASAPAndroid lib.

There are at least two interesting tasks to solve in such a multi (ad hoc) protocol environment. Peers can connect over more than one point-to-point connection. It is a wast of resource to have two **identical data exchanges over different protocols**.

The second problem comes with ad hoc networks. Let’s call it **flickering**. Ad hoc connection have a certain communication range, like about 10 meters with Bluetooth. The range is highly sensible to the actual environment. That is not a problem for us.

Peers who are at the edge of this communication range could have the tendency to establish and loos the connection. An established connection would be basis of an ASAP encounter. But what, if this connection breaks down and is re-established a second later? We are talking about cellphones with limited battery power. We have to avoid this flickering effect.

We tackled those problems with the [ASAPEncounterManager](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPEncounterManager.html). 

Do not use a [ConnectionHandler](./ConnectionHandler) directly in your code but a single instance of EncounterManager. 

```java
void handleEncounter(StreamPair streamPair, EncounterConnectionType connectionType) throws IOException;
```
Call this method once a point-to-point connection is created. Hint about our StreamPair can be found [here](./Utils#streamlinks). Your environment must have only on instance (see also _singleton pattern_). In that case, it keeps track of each encounter regardless used point-to-point protocol.

A call on ```handleConnection``` would never be refused, though. If you want an encounter - you get it. It is better to call another method before.

```java
boolean shouldCreateConnectionToPeer(CharSequence addressOrPeerID, EncounterConnectionType connectionType);
```
This methods helps to avoid the _flickering_. Call this method before launching an encounter and if you already have got a peer id. Call ```handleEncounter```if it return true.

There is another very interesting problem. It comes up sporadic but to often to ignore it. It took more than a day to understand this race condition and another one to solve it. We discusses that issue in the java doc in a variant of [handleEncounter](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPEncounterManager.html#handleEncounter-net.sharksystem.streams.StreamPair-net.sharksystem.asap.EncounterConnectionType-boolean-).

# EncounterManager implementation
There is a single implementation and there are no plans to implement another one: [ASAPEncounterManagerImpl](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPEncounterManagerImpl.html)

```java
ASAPConnectionHandler handler = ...;
ASAPEncounterManager em = new ASAPEncounterManagerImpl(handler);
```

It requires an ```ASAPConnectionHandler``` object reference. How can you get one? Learn about [ConnectionHandler](./ConnectionHandler).

You should also find out more about our [ASAPHub](https://github.com/SharedKnowledge/ASAPHub/wiki) projects. It makes supports ASAP encounter of plain Internet. We are going to add Onion Networks support (TOR) as soon as possible.