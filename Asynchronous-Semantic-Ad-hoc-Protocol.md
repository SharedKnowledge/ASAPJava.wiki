* [What is it (not)](#what-is-it-not)
    * [P2P / P4P](#peer-to-peer--peer-for-peer)

# What is it (not)
ASAP is a [routing protocol](https://en.wikipedia.org/wiki/Routing_protocol) on [ISO/OSI layer 3](https://en.wikipedia.org/wiki/OSI_model#Layer_3:_Network_Layer). ASAP uses and requires a layer 2 protocol but differs fundamentaly from IP. ASAP is explicitly defined and implemented to work on unreliable, even short-time connections, especially **ad-hoc networks**. 

_ASAP supports large scale but loosely coupled mobile networks_. It is assumed that devices establish a connection from time to time. It is not assumed that those connections are stable or can be re-established. ASAP apps run on mobile devices which _cannot_ guide its bearer (probably a human) in any direction.

If you want to implement a mobile app for smartphones using e.g. Bluetooth, Wifi-direct - ASAP will most probably fit. IoT systems that harvest data from a bunch of sensors can be an efficient ASAP application, see [ASAP examples apps](./asapProjects).

ASAP supports address but even more _content based routing_. IP routing is address based. Data packages are transmitted towards an address regardless its content. Data are routed based on a **semantic** content description with content based routing networks. 

ASAP _is not_ an ad-hoc routing protocol like DSDV or DSR. Those protocols refuse routing whenever no connecting between nodes exists in a given moment of time. ASAP is a [store and forward protocol](https://en.wikipedia.org/wiki/Store_and_forward) instead. It can run as pure [gossip protocol](https://en.wikipedia.org/wiki/Gossip_protocol). It is an **asynchronous** protocol.

ASAP has some little similarities to [software agents](https://en.wikipedia.org/wiki/Software_agent). ASAP is not an agent language nor protocol. ASAP would be a suitable basis of an agent protocol for mobile decentralized ad-hoc networks, though.

ASAP has similar goals as [JXTA](https://en.wikipedia.org/wiki/JXTA). It focus on decentralized communication but in mobile ad-hoc networks. ASAP is not an overlay network of an IP network. It has less requirements.

## Peer-to-Peer / Peer-for-Peer
ASAP is not a P2P protocol nor should an ASAP applications understood as P2P systems. 

P2P systems have a well-defined structure. Peers can join and leave the system. Peers know at least one peer in the system. Nearly all P2P systems are IP overlay networks. P2P are meant to implement decentralized Internet application. Temporary loss of Internet access can usually be tolerated but not for a long time. Peers are joint together in a strictly defined way to make up an overall system – the P2P system, e.g. a blockchain. Mobile P2P applications still rely on stable Internet access.

ASAP does _not_ define a structure. ASAP does _not_ assume that a peer knows any other peer before startup. ASAP does _not_ expect or require a stable layer 3 protocol as basis like IP and the world-wide Internet. ASAP is layer 3 protocol instead. ASAP peers try to establish a connection to others in their surrounding whenever possible (and granted) and with any protocol available. We call it a peer _encounter_. There is no _online_ for ASAP peers. ASAP networks can be seen large-scale (think at least in an urban scale) scatternets with permanent losses and creation of connections. _Similarities to human verbal communication are not coincidental._

ASAP peers take messages from applications and keep it. They deliver those messages as soon as possible. Peers can route messages based on  semantic routing descriptions. That semantic routing can be a powerful feature but also fully ignored - depending on application requirements.

Those features can (and shall) be (re-)defined by ASAP applications. On app might find it useful to spread all messages to any peer available. Others might define a closed group of peers which route data. ASAP apps can be gossip chats but also high secure information systems.

ASAP applications are no P2P applications. P2P peers already know each other. Their behaviour is clearly defined. ASAP peers are context-aware and adaptiv. They do not only transfer data peer **to** peer but perform actions: One peer **for** another. It is a **Peer-for-Peer (P4P)** system.

# Working with this Library
Our goal is providing a library that makes implementing ASAP applications as easy as possible. This [ASAPJava project](https://github.com/SharedKnowledge/ASAPJava/releases) comprises the protocol implementation and any relevant application logic. 

This libary can be used to solve two general different tasks: Building applications and implement platform specific libraries. I assume, that most of you are going to implement an ASAP application. There are already some [existing ASAP applications](./asapProjects). Have a look.

I think, that platform support is more our task but you are very welcome to proof me wrong. 

## Application development
You plan to implement an ASAP application. That’s great. You biggest challenge is not programming but of conceptual nature. What is a distributed peer-based application? It is software that runs on different entities / devices / _what-ever-you-want-to-call-it_ simultaneously. Let also call the sum of your hard- and software and that library a peer. It is **your application peer** that uses ASAP to exchange data. You are about implementing **your own P4P application**.

The overall system is made up of a number your application peer who communicate. Here is the challenge: Any communication between peers must be broken down to asynchronous message exchange. 

There is no server, no centralized data base, nothing of that kind. Any communication is message exchange. No exceptions. 

Implementing an ASAP application is very simple from that perspective and should follow those steps:

1. Are there different message types?
There are at least two different message types in a chat application: One is to create a new chat-room. Another type would be used to exchange actual messages within such a room. 

2. Decide if those different types suggest to have even different sub applications within your app. Maintaining a contact list in a chat application is better seen as another application than only another message type. But that is up to you.

3. Define message structure for each message type.

4. Define a protocol. Are their dependencies between message. Must e.g. one message of some kind be sent before another one?

You should read the little [Application Developer Guide](https://github.com/SharedKnowledge/ASAPJava/wiki/Implement-an-ASAP-application) if your reached this point.

## Platform support
ASAP peers met. We talk about an encounter. Hugh word for a quite prosaic thing from a technical point of view. It is just one method which is defined in an interface [ASAPConnectionHandler](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPConnectionHandler.html)

```java
ASAPPeerService peer = ..;// see developers guide
InputStream is = ..; // comes from somewhere
OutputStream os = ..; // comes from somewhere
peer.handleConnection(is, os);
```
That is the only relation between this library that implements a layer 3 protocol and the underlying point-to-point protocol, most probably on layer 2.

The question is: Where do both objects (InputStream and OutputStream) come from? The answer is **platform specific**.

On pure Java, both streams could be created by e.g. setting up a TCP connection. That's what we do in [the test support](Implement-an-ASAP-application#asaptestpeerfs).

[TODO]
The most important element this library is the **ASAP Peer**. 

Peers can meet. We call it an [encounter](../ASAP-Session). In technical terms: Both peers get a communication channel which can be based on Bluetooth, Wifi-direct, LoRa or I2P or whatsoever. A peer will run an ASAP session on this channel.

**ASAP does not require Internet access** as (nearly any) P2P network. It has even less requirements on the underlying protocol. Any connection will do. ASAP can be used to implement P2P applications, even a digital currency. We work on that in other projects.

Application developers do not have to care about session management or establishing connections. Projects like [ASAPAndroid](https://github.com/SharedKnowledge/ASAPAndroid/wiki) support different platforms. This little developer guide is mean to support you in writing an ASAP based application. It will also explain how to test and finally to deploy it.


P2P systems already define a structure, a protocol and require Internet access. P4P ASAP applications can define their own structure (or even non) and choose their own network. They can even switch networks. That makes them more flexible. ASAP app using ad-hoc networks only do not need any further communication infrastructure. The only apps that would instantly work when we set foot on e.g. Mars.

