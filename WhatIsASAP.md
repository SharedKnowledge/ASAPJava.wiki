# Peer-to-peer
All P2P systems are about data. There are at least to classes of P2P systems, though.

**DHT, Chord, Pastry, Kademlia** are created to optimized network throughput. E.g. huge data (like a video) are split into pieces and distributed over several peers instead of a single server. Application would reassemble this huge resource by its pieces. Network throughput gets better if pieces take different ways through the network. Kademlia introduced means to duplicate resources.

**Blockchains** are different. All peers need all information to produce a consensus, e.g. if transaction is valid. It is not about network throughput but consensus.

Both classes of P2P systems are based on an IP network, most likely the **Internet**. Those systems do not run without Internet access. That's an interesting fact since P2P is often associated with resilience. That is only partly true. A blockchain can work if a number of peers go offline. DHT would not. No blockchain based application would work without Internet access, though.

## Internet makes communication resilient but..

Internet was build to avoid a loss of communication after a large scale nuclear strike. Internet is a decentralized networks that adopts to changing communication paths. It is not about data. It is about relaying data over a changing network over greater distances. 

Internet as its whole can hardly be shut down. Internet traffic is watched, though. Internet access can get lost or can be deliberately restricted. A natural disaster that destroys local communication infrastructure has the same effect as a dictatorial regime that cuts connection.