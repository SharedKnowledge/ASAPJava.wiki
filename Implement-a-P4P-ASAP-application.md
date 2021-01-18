* [Concepts (P4P versus P2P](#concepts)
* [ASAP Peer](#asap-peer)

# Concepts
The most important element this library is the **ASAP Peer**. 

Peers can meet. We talk about an [encounter](../ASAP-Session). It means: Both peers get communication channel. It can be based on Bluetooth, Wifi-direct, LoRa or I2P or whatsoever. A peer will run an ASAP session on this channel.

**ASAP does not require Internet access as (nearly any) P2P network**. ASAP is not basis of an P2P system as e.g. blockchain technology. It has even less requirements on the underlying protocol. Any connection will do. ASAP can be used to implement P2P applications, even a digital currency. We work on that in other projects. I prefer

Application developers do not have to care about session management or establishing connections. Projects like ASAPAndroid support different platforms. This little developer guide is mean to support you in writing an ASAP based application. It will also explain how to test and finally to deploy it.

I prefer the term peer for peer **(P4P) systems**. You write code that is used whenever your application meets another one. Your code prepares your application for a communication with other peers. Your application does not necessarily knew other peers before or even have established some sort of structure. **ASAP P4P peers are meant to react ad-hoc channels which can come and go. P2P peers must know others and will not work without Internet access.**

# ASAP Peer
An [ASAPPeer](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPPeer.html) can send and receive messages. Message exchange is performed asynchronously. You application can produce a message which is delivered as-soon-as-possible – in other words: Whenever a peer encounter happens.

You application logic will mostly rely on two methods only: send and receive a message.


[sendASAPMessage](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPMessageSender.html#sendASAPMessage-java.lang.CharSequence-java.lang.CharSequence-byte:A-)

* appName.. A string preferable following the MIME structure like application/x-yourappname
* uri.. string that helps your app to distinguish message types or seperate a context like chat rooms 
* content .. number of bytes

