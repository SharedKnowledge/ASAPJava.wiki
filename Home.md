# Ad-hoc Asynchronous Semantic Protocol (AASP).

## Assumptions: Highly dynamic (owner based) ad-hoc network
Mobile devices can create ad-hoc networks based on short range protocols. There are number of routing protocols. Most of them recognize changes in network topology and adjust their routing tables accordingly. Devices which left the network are forgotten sooner or later. 

We are interested in a different scenario. We assume mobile devices to be owned by human users. Their devices can establish an ad-hoc network whenever their owners met. Devices leaving an ad-hoc network are very likely be seen again. The ASAP protocol is based on those assumptions. Use this library if they hold for your project as well.

## General usage
ASAP assumes that your application produces messages. ASAP can store and disseminate those messages. A lot of apps communication pattern can be broken down to messages exchange. Apparently, messenger applications are the best examples. But even communication within a distributed calender app can be understood and implemented as message exchange: Each change is described in a message which is to be sent to all particiants of that app.

### no server
Consequent usage of the [command pattern](https://en.wikipedia.org/wiki/Command_pattern) can lead to a server free (and maybe fully distributed application). Writing centralized apps is even more simple.

## Terminology
Each peer has its own era. It is incremented whenever a new peer has established a connection. 

### ASAPStorage
An ASAP storage runs with your application on the same machine. Your application can issue messages and store them with ASAP. ASAP takes care of message dissemination. There can be different implementations of an ASAPStorage.
Version 1 supports file system persistency. A storage reference can be retrieved with this code:

`ASAPStorage appStorage = ASAPEngineFS.getASAPStorage(APP_OWNER_NAME, APP_FOLDER);`

ASAPStorage is an interface, see [ASAPStorage javadoc](http://sharksystem.net/javadoc/asap/net/sharksystem/asap/ASAPStorage.html)

### Adding a message / URI
Adding a message to the local storage is easy:
`appStorage.add("http://myMessenger.sample", "AppMessage");`

A message is kept as string (next release will support bytes as well). The first URI parameter
is optional (and can be null). It is strongly recommended to use it, though. That URI describes
what that message fits to, mostly to what application. 

ASAP simply transfers messages. Message recipients could use a hint what application should 
deal with a received message. Just define a URI and use it for your application. 

`appStorage.addRecipient("http://myMessenger.sample", "PeerX");`
adds a recipient to an URI. From now on, your local ASAP engine send messages (with that URI) to PeerX whenever
the have established an ad-hoc network.

### chunk management

There should be one and only one ASAPStorage for each application (except very good reasons requires otherwise).
An ASAPStorage is split into two major parts: 
1. one part keeps messages which are produced from the local application (your application)
2. another part hold messages which are receiced from others via an ad-hoc communication

`ASAPChunkStorage localStorage = appStorage.getChunkStorage();`
produces a reference on the local storage, see [getChunkStorage()](http://sharksystem.net/javadoc/asap/net/sharksystem/asap/ASAPStorage.html#getChunkStorage--)

`ASAPChunkStorage incommingStorage = appStorage.getIncomingChunkStorage("PeerX");`
produces a reference on the storage which stores messages received from a peer called PeerX, 
see [getIncomingChunkStorage()](http://sharksystem.net/javadoc/asap/net/sharksystem/asap/ASAPStorage.html#getIncomingChunkStorage-java.lang.CharSequence-)

`appStorage.getSender();` produces a list of peer names from which messages arrived.



Use [ASAPStorage javadoc](http://sharksystem.net/javadoc/asap/net/sharksystem/asap/ASAPStorage.html)
for more details on ASAPStorage capabilities.

## Chunk
A chunk is a container for an arbitrary number of CharSequences (Strings). Those Strings can be
lines of a chat, commands e.g. for a database, protocol units of another protocol (e.g. ASIP) etc. pp. 
Each has chunk has a URI which can be used to declare it's content in an application specific manner.
Each chunk also contains a list of recipients - names of peer which are to be kept in sync.

Internally, each era change results in creation of a new chunk portion. That implementation detail 
is hidden in the API, though.

## ASP3 engine / Chunk synchronization
Whenever two peers meet, a new era is declared for both sides. The ASP3 engine keeps a
list of peers an in which era they met. That list can get lost. In that case or after setting
up a new engine, each peer is recognized as a new peer and added to the list.

After connection establishment, the engine send all chunk lines to the remote peer
which are created after last encounter. This can be all lines if that peer wasn't met
before.

Incorperation of newly arrived chunk portions are not handled by the engine. Developers
have to offer an ASP3reader that takes those lines and performs application specific 
tasks (e.g. adding lines to a chat, perform database operations, add or drop ASIP messages
etc. pp.

ASP3Readers can also add newly received lines to a local chunk which easily leads to
a store-and-forward of messages in a spontaneous local ad-hoc network. That's the main
reason of the ASP3 protocol and that engine.





