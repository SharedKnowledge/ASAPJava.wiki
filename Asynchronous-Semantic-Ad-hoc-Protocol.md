* [What is it (not)](#what-is-it-not)
    * [Peer-to-Peer](#peer-to-peer)

# What is it (not)
ASAP is a [routing protocol](https://en.wikipedia.org/wiki/Routing_protocol) on [ISO/OSI layer 3](https://en.wikipedia.org/wiki/OSI_model#Layer_3:_Network_Layer). ASAP uses and requires a layer 2 protocol but differs fundamentaly from IP. ASAP is explicitly defined and implemented to work on unreliable, even short-time connections, especially **ad-hoc networks**. 

If you want to implement a mobile app for smartphones using e.g. Bluetooth, Wifi-direct - ASAP will most probably fit. IoT systems that harvest data from a bunch of sensors can be an efficient ASAP application, see [ASAP examples apps](./asapProjects).

ASAP supports address but even more _content based routing_. IP routing is address based. Data packages are transmitted towards an address regardless its content. Data are routed based on a **semantic** content description with content based routing networks. 

_ASAP supports large scale but loosely coupled mobile networks_. It is assumed that devices establish a connection from time to time. It is not assumed that those connections are stable or can be re-established. ASAP apps run on mobile devices which _cannot_ guide its bearer (probably a human) in any direction.

ASAP _is not_ an ad-hoc routing protocol like DSDV or DSR. Those protocols refuse routing whenever no connecting between nodes exists in a given moment of time. ASAP is a [store and forward protocol](https://en.wikipedia.org/wiki/Store_and_forward) instead. It can run as pure [gossip protocol](https://en.wikipedia.org/wiki/Gossip_protocol). It is an **asynchronous** protocol.

ASAP has some little similarities to [software agents](https://en.wikipedia.org/wiki/Software_agent). ASAP is not an agent language nor protocol. ASAP would be a suitable basis of an agent protocol for mobile decentralized ad-hoc networks, though.

ASAP has similar goals as [JXTA](https://en.wikipedia.org/wiki/JXTA). It focus on ad-hoc communication and mobile networks, though. ASAP is not only a overlay network of an IP network.

## Peer-to-Peer
ASAP is not a P2P protocol nor should an ASAP applications understood as P2P systems. 

P2P systems have a well-defined structure. Peers can join and leave the system. Peers know at least one peer in the system. Nearly all P2P systems are IP overlay networks. P2P are meant to implement decentralized Internet application. Temporary loss of Internet access can usually be tolerated but not for a long time. Peers are joint together in a strict defined way to make up an overall system – the P2P system, e.g. a blockchain. Mobile P2P applications still rely on stable Internet access.

ASAP does _not_ define a structure. ASAP does _not_ assume that a peer knows any other peer before startup. ASAP application can add structures and pre-defined peers, though. ASAP does _not_ expect or require a stable layer 3 protocol as basis like IP and the world-wide Internet. ASAP is layer 3 protocol instead. ASAP peer try to establish a connections to any peer in it surrounding whenever possible (and granted). 


[TODO]
I prefer the term **peer for peer (P4P)** systems to describe ASAP applications in particular and decentralized ad-hoc based applications in general. P2P systems are (nearly always) Internet overlay networks. P2P systems have a pre-defined structure. Peer can join and leave but the structure remains. Peers have to know other peers and require the underlying Internet to function. 

ASAP peers are different. The can start without knowing other peers. Your application code describes what peer have to do during an encounter. Your code make a peer react. Your code is **for** the peer instead using an existing P2P network. ASAP peer do not simply reply **to** peers or offers services **to** peers. ASAP peer can show different reactions depending on the encountered peer. An ASAP peer reaction is created **for** this peer in this given context. It is more a **for** than a **to** - a **P4P system**.


# Concepts

The most important element this library is the **ASAP Peer**. 

Peers can meet. We call it an [encounter](../ASAP-Session). In technical terms: Both peers get a communication channel which can be based on Bluetooth, Wifi-direct, LoRa or I2P or whatsoever. A peer will run an ASAP session on this channel.

**ASAP does not require Internet access** as (nearly any) P2P network. It has even less requirements on the underlying protocol. Any connection will do. ASAP can be used to implement P2P applications, even a digital currency. We work on that in other projects.

Application developers do not have to care about session management or establishing connections. Projects like [ASAPAndroid](https://github.com/SharedKnowledge/ASAPAndroid/wiki) support different platforms. This little developer guide is mean to support you in writing an ASAP based application. It will also explain how to test and finally to deploy it.


P2P systems already define a structure, a protocol and require Internet access. P4P ASAP applications can define their own structure (or even non) and choose their own network. They can even switch networks. That makes them more flexible. ASAP app using ad-hoc networks only do not need any further communication infrastructure. The only apps that would instantly work when we set foot on e.g. Mars.

