* [What is it (not)](#what-is-it-not)
    * [P2P / P4P](#peer-to-peer--peer-for-peer)
* [Working with this Library](#working-with-this-library)
    * [Application development](#application-development)
    * [Platform support](#platform-support)

# What is ASAP (not)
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
