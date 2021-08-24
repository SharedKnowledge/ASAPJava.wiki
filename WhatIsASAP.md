# Peer-to-peer
All P2P systems are about data. Their are two major classes of P2P system with very different goals.

**DHT, Chord, Pastry, Kademlia** are created to optimized network throughput. Huge data (like a video) are split into pieces and distributed over several peers instead of a single server. Application would reassemble this huge resource by its pieces. Network throughput if optimzed if pieces take different ways through the network. That is what those P2P system to: **data allocation**. Kademlia introduced even means to _duplicate_ resources.

**Blockchains** are different. All peers need all information to produce a consensus, e.g. if financial transaction is valid. It is not about network throughput but **consensus** in a group of peers.

Both P2P system classes use IP network, most likely the **Internet**. That's an interesting fact since P2P is often associated with _resilience_. That is only partly true. A blockchain can work if a number of peers are offline. DHT would not. No blockchain based _application_ would work without Internet access.

## Internet makes communication resilient but..

Internet was build to avoid a loss of communication after a large scale nuclear strike. Internet is a decentralized adaptive network. It is not about data or application logic. Internet can route data over a world-wide network. There is no such thing like _Internet application_. There are applications using the Internet, like a lot of P2P systems.

The worldwide Internet can hardly be shut down. Internet _access_ can get lost or can deliberately be restricted. A natural disaster can have same effect as a dictatorship: Limited or lost Internet connectivity. Applications need a way to access a router in Internet. There is no Internet access if that last mile is gone / or resticted.

We all know that Internet traffic is watched at least since 2014.

## Resilient P2P: Humanity and ASAP/Shark
We like to think human society as a P2P system. Humans share their thoughts, information and many more when they meet. Each encounter is a chance to share something. Internet brought people together over great distances. But human interaction worked great without a centralized network over thousands of years and still works fine of no communication infrastructure is available.

That is another kind of P2P network. It is a system of autonomous peers. Peers can maybe move. In any case, peers can have information. Peers can meet. Peers can share information. Peer can decide to relay information. 

This kind of P2P system can use Internet but does not rely on it. 

**That is what we do. That is ASAP. That is Shark (SharedKnowledge).**