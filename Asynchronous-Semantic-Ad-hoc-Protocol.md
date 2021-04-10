* [What is it (not)](#what-is-it-not)
    * [P2P / P4P](#peer-to-peer--peer-for-peer)
* [Working with this Library](#working-with-this-library)
    * [Application development](#application-development)
    * [Platform support](#platform-support)

# What is it (not)
ASAP is a [routing protocol](https://en.wikipedia.org/wiki/Routing_protocol) on [ISO/OSI layer 3](https://en.wikipedia.org/wiki/OSI_model#Layer_3:_Network_Layer). ASAP uses and requires a layer 2 protocol but differs fundamentaly from IP. ASAP is explicitly defined and implemented to work on unreliable, even short-time connections, especially **ad-hoc networks**. 

_ASAP supports large scale but loosely coupled mobile networks_. It is assumed that devices establish a connection from time to time. It is not assumed that those connections are stable or can be re-established. ASAP apps run on mobile devices which _cannot_ guide its bearer (probably a human) in any direction.

If you want to implement a mobile app for smartphones using e.g. Bluetooth, Wifi-direct - ASAP will most probably fit. IoT systems that harvest data from a bunch of sensors can be an efficient ASAP application, see [ASAP examples apps](./asapProjects).

ASAP supports address- but even more _content based routing_. IP routing is address based. Data packages are transmitted towards an address regardless of its content. Data are routed based on a **semantic** content description with content based routing networks. 

ASAP _is not_ an ad-hoc routing protocol like DSDV or DSR. Those protocols refuse routing whenever no connection between nodes exists in any given moment. ASAP is a [store and forward protocol](https://en.wikipedia.org/wiki/Store_and_forward) instead. It can run as pure [gossip protocol](https://en.wikipedia.org/wiki/Gossip_protocol). It is an **asynchronous** protocol.

ASAP has some small similarities to [software agents](https://en.wikipedia.org/wiki/Software_agent). ASAP is not an agent language nor protocol. ASAP would be a suitable basis of an agent protocol for mobile decentralized ad-hoc networks, though.

ASAP has similar goals as [JXTA](https://en.wikipedia.org/wiki/JXTA). It focuses on decentralized communication but in mobile ad-hoc networks. ASAP is not an overlay network of an IP network. It has less requirements.

## Peer-to-Peer / Peer-for-Peer
This section becomes somewhat philosophical. It can be ignored without harm. It would not harm to read it either :)

ASAP is not a P2P protocol nor should an ASAP application be understood as a P2P system. 

P2P systems have a well-defined structure. Peers can join and leave the system. Peers know at least one peer in the system. Nearly all P2P systems are IP overlay networks. P2P systems are meant to implement decentralized Internet application. Temporary loss of Internet access can usually be tolerated but not for a long time. Peers are joined together in a strictly defined way to make up an overall system – the P2P system, e.g. a blockchain. Mobile P2P applications still rely on stable Internet access.

ASAP does _not_ define a structure. ASAP does _not_ assume that a peer knows any other peer before startup. ASAP does _not_ expect or require a stable layer 3 protocol as basis like IP and the world-wide Internet. ASAP is a layer 3 protocol instead. ASAP peers try to establish a connection to others in their surrounding whenever possible (and granted) and with any protocol available. We call it a peer _encounter_. There is no _online_ for ASAP peers. ASAP networks can be seen as large-scale (think at least in an urban scale) scatternets with permanent losses and creations of connections. _Similarities to human verbal communication are not coincidental._

ASAP peers take messages from applications and keep it. They deliver those messages as soon as possible. Peers can route messages based on semantic routing descriptions. That semantic routing can be a powerful feature but also fully ignored - depending on application requirements.

Those features can (and shall) be (re-)defined by ASAP applications. One app might find it useful to spread all messages to any peer available. Others might define a closed group of peers which route data internally. ASAP apps can be gossip chats but also high secure information systems.

ASAP applications are no P2P applications. P2P peers already know each other. Their behaviour is clearly defined. ASAP peers are context-aware and adaptive. They do not only transfer data peer **to** peer but perform actions: One peer **for** another. I prefer to call it a **Peer-for-Peer (P4P)** system.

# Working with this Library
Our goal is providing a library that makes implementing ASAP applications as easy as possible. This [ASAPJava project](https://github.com/SharedKnowledge/ASAPJava/releases) comprises the protocol implementation and any relevant application logic. 

This libary can be used to solve two general different tasks: Building applications and implement platform specific libraries. I assume, that most of you are going to implement an ASAP application. There are already some [existing ASAP applications](./asapProjects). Have a look.

I think, that platform support is mostly our task but you are very welcome to proof me wrong. 

There is a little movie that explains the [core concepts on a basic example](http://sharksystem.net/asap/ASAPCoreConcepts.mkv) in 10 minutes. This library comes with a [rudimentary user interface](http://sharksystem.net/asap/ASAP_UI_Call4Tests.mkv) which can be used to "play" with ASAP. It can also be used to implement JUnit-Tests. **That's a call for help**. If you find bugs - please issue bug descriptions with a scenario description. It would help a lot. Thank you very much.

## Application development
You plan to implement an ASAP application. That’s great. Your biggest challenge is not programming but of conceptual nature. What is a distributed peer-based application? It is software that runs on different entities / devices / _what-ever-you-want-to-call-it_ simultaneously. Lets also call the sum of your hard- and software and that library a peer. It is **your application peer** that uses ASAP to exchange data. You are about implementing **your own P4P application**.

The overall system is made up of a number of your mobile application peers which meet from time to time and exchange data. Here is the challenge: Any communication between peers must be broken down to an asynchronous message exchange. 

There is no server, no centralized data base, nothing of that sort. Any communication is message exchange. No exceptions. 

Implementing an ASAP application is very simple from that perspective and should follow those steps:

1. Are there different message types?
There are at least two different message types in a chat application: One is to create a new chat-room. Another one is used to exchange actual messages within such a room. 

2. Decide if those different types suggest to have even different sub applications within your app. Maintaining a contact list in a chat application is better seen as another application than only another message type. But that is up to you.

3. Define the message structure for each message type.

4. Define a protocol. Are there dependencies between messages. Must e.g. one message of some kind be sent before another one?

You should read the little [Application Developer Guide](./Implement-an-ASAP-application) if you have reached this point.

## Platform support
When ASAP peers meet, we talk about an encounter. Hugh word for a quite prosaic thing from a technical point of view. It is just one method which is defined in an interface [ASAPConnectionHandler](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPConnectionHandler.html)

```java
ASAPPeerService peer = ..;// see developers guide
InputStream is = ..; // comes from somewhere
OutputStream os = ..; // comes from somewhere
peer.handleConnection(is, os);
```
That is the only relation between this library that implements a layer 3 protocol and the underlying point-to-point protocol, most probably on layer 2.

The question is: Where do both objects (InputStream and OutputStream) come from? The answer is **platform specific**.

On pure Java, both streams could be created by e.g. setting up a TCP connection. That's what we do in [the test support](Implement-an-ASAP-application#asaptestpeerfs).

The [ASAPAndroid project](https://github.com/SharedKnowledge/ASAPAndroid/wiki) supports and Android environment. This library helps to set up Bluetooth, Wifi-direct and LoRa connections and to initiate peer encounters. It does anything what is necessary for the management of layer 2 protocols but not more.

ASAP Android applications can (and shall) use interfaces which are already defined in this library. See [ASAPAndroid](https://github.com/SharedKnowledge/ASAPAndroid/wiki) and this [developer guide](./Implement-an-ASAP-application) for details.

You can support ASAP support for your own environment. I have no plans to write a developers guide for this task. It is not difficult, though. Actually, it is quite simple if you are familiar with your target platform. Do not hestitate to contact me for any questions.
