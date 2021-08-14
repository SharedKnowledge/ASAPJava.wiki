# Peer-to-peer
All P2P systems are about data. There are at least to classes of P2P systems, though.

**DHT, Chord, Pastry, Kademlia** are created to optimized network throughput. E.g. huge data (like a video) are split into pieces and distributed over several peers instead of a single server. Application would reassemble this huge resource by its pieces. Network throughput gets better if pieces take different ways through the network. Kademlia introduced means to duplicate resources.

**Blockchains** are different. All peers need all information to produce a consensus, e.g. if transaction is valid. It is not about network throughput but consensus.