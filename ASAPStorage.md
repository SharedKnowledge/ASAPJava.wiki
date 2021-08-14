ASAP peers received message from to sources:

* applications use their local peers to deliver messages
* peers receive message during an encounter and notify their listeners

All messages are stored in a local [ASAPStorage](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPStorage.html).

Developers are free to use this storage. Developers can also choose to ignore this storage an implement their own data management. 
Application get informed about any received message and can store it e.g. in a local data base. You can ignore this chapter in that case.

Messenger like applications should consider using the storage. ASAP comes very close to a messenger by design. ASAPStorage offers methods which
make implementing a messenger app very simple.

This code show how to get an object reference to peers' storage:

```java
static final CharSequence YOUR_APP_NAME = "application/x-yourAppName";
static final CharSequence YOUR_URI = "yourSchema://example";
...
ASAPPeer alicePeer = ...;
ASAPStorage aliceStorage = alicePeer.getASAPStorage(appName)
```
Each application, each format, has got its own storage. You need you application name (e.g. ```YOUR_APP_NAME```) to access a storage.

# access sent messages
ASAPStorage has different methods to access messages. We highly recomment using [ASAPChannel](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPChannel.html)

```java
ASAPChannel channel = aliceStorage.getChannel(YOUR_URI);
```
Each message is sent with a URI. (Uri ```null``` is considers a uri as well - the null-uri if you will). Each message is also sent (and tagged) with an era. An ASAPChannel hides eras and produces a sorted chain of messages. Developers only need a uri but do not have to care about an era.

The following code produces list of message sent by your application:
```java
ASAPMessages messages = channel.getMessages(true);
int size = messages.size();
Iterator<byte[]> messIter = messages.getMessages()
```
You already know [ASAPMessages](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPMessages.html) from the message received listener example. Number of messages are relevant in most cases. Application can get an iterator the process any message, e.g. to present it in a GUI.

# access send and received messages
```java
ASAPMessages messages = channel.getMessages();
```
This code would produce a list messages including sent _and received_ messages. Sent messages would come first, followed by received messages in an arbitrary order.

Your applications define message structure. Your application would be able to define an order between message if their is one. You could implement a [ASAPMessageCompare](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPMessageCompare.html) object. It must only implement a single method: 

```java
boolean earlier(byte[] messageA, byte[] messageB);
```

You could produce an ordered list of messages received from all peers including the local one.
```java
ASAPMessageCompare yourMessageCompare = ...;
// produce an ordered list of messages
ASAPMessages messages = channel.getMessages(yourMessageCompare );
```
# access received messages
Received messages are stored in an ASAPStorage. Each peer gets its own sub-storage. The following code produces a list of peers from which messages arrived:

```java
List<CharSequence> peerIDs = aliceStorage.getSender;
CharSequence firstPeerID = peerID.get(0); // assumed list is not empty
ASAPStorage sendersStorage = aliceStorage.getExistingIncomingStorage(firstPeerID);
```
The last line produces an object reference of this storage. This object reference is of type ASAPStorage again and provides means to get 
access to a channel. Those channel object would only contain messages received from the peer. The won't be any sender within that storage.




Each ASAP application keeps its data in an [ASAPStorage](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPStorage.html). There are as many ASAPStorage in a peer as applications.

There is not need for ASAP application to access those storages at all. On the contrary, it is a really good idea to build an ASAP application that uses this library only as it was planned to be: a message routing protocol.

Nevertheless, messages are stored. And sometimes it might be easier or requires less resource to just access those messages instead of keeping a copy in an application specific database. We cannot make that decision but provide a documentation. The general concept of ASAP message storing is explained. Some specifics and deeper insights into the API come later. 

[Application can send and receive messages with the ASAPPeer interface](./Implement-an-ASAP-application#send-a-message). A message is sent with a specific [format](./Implement-an-ASAP-application#message-structure#message-structure).

There is an ASAPStorage for each format. An ASAPStorage keeps all messages of an ASAP application. It can be seen as an in- and outbox in an e-mail system. 

Each [ASAPStorage](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPStorage.html) has got an 
[ASAPChunkStorage](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPChunkStorage.html) which holds a number of [ASAPChunk](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPChunk.html)s. A chunk is a collection of ASAP message with the same uri. There are at least as many different chunks different uris in our application. This code snippet is from was used to explain [how to send a message](./Implement-an-ASAP-application#send-a-message).

```java
public static final String FORMAT = "application/x-YOUR_APP_FORMAT";
public static final String MESSAGE_URI = "YOUR_APP://message";
...
ASAPPeer yourPeer = ..;
...
byte[] yourMessageContent = ..; // create it

// send message
yourPeer.sendASAPMessage(FORMAT , MESSAGE_URI , yourMessageContent);
```
This message is stored for later or immediate (usally both) delivery. The following code illustrates how to get access to the ChunkStorage where this message is stored:

```java
public static final String FORMAT = "application/x-YOUR_APP_FORMAT";
...
ASAPPeer asapPeer = ..; // got an object reference from somewhere else
ASAPStorage  asapStorage = asapPeer.getASAPStorage(FORMAT);
ASAPChunkStorage chunkStorage = asapStorage.getChunkStorage();
```
There is one other thing to understand before we get access to our message again: It is the **era**.

Each ASAPStorage has got an era. It is initialized with zero. The era can be changed whenever _a) the peer encounters another one or loses a connection_. The era is changed if _b) also at least one new message was added to this storage_ by calling [yourPeer.sendASAPMessage()](sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPMessageSender.html).

We have anything we need to find our message in the storage:

```java
int era = asapStorage.getEra(); // current era
ASAPChunk asapChunk = chunkStorage.getChunk(MESSAGE_URI, era);
int numberMsg = asapChunk.getNumberMessage(); // how many are there?
// get messages
Iterator<byte[]> messages = asapChunk.getMessages();
while(messages.hasNext()) {
    byte[] message = messages.next();
    // do something useful
}
```
# Era counting
Each storage has its own era. There is no peer wide era. An era is only incremented if a message was added _and_ peers are encountered.
As more messages an application produces message as faster grows the era. 

Era is of type Integer. The initial era is zero. It grows until it reaches the maximum value that can be represented with an integer. The next era ist zero again. Yes, message are removed after a while when an era comes back. This will usually take quite a while.

You do not have to bother with era arithmetic, though. If you have the need to calculate a previous or following era use the appropriate method:

```java
int era = asapStorage.getEra(); // current era
int previousEra = asapStorage.getPreviousEra(era);
int nextEra = asapStorage.getNextEra(era);
int oldestEra = asapStorage.getOldestEra(); // era of the oldest chunk in this storage
```

# ASAPChannel
Message are seen as a more or less constant flow. Message with the same URI are kept in same chunk until era changes. There are a number of algorithms which do not care about era but a list of message in their original order. That feature is provided by [ASAPChannel](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPChannel.html).

```java
ASAPChannel channel = asapStorage.getChannel(MESSAGE_URI); // current era
Iterator<byte[]> messages = channel.getMessages();
```
A channel object provides e.g an interator of message not only from one chunk but from all chunks in the right order.

[TODO: recipients and extraData]

# Incoming Messages
Message can be retrieved during a peer encounter. Those message are kept in an incoming storage.

```java
// get a (maybe empty) list of all peers we received message from
List<CharSequence> sender = asapStorage.getSender();
// get storage that contains message of this application from "Alice"
ASAPStorage aliceIncomingStorage = asapStorage.getExistingIncomingStorage("Alice");
```
