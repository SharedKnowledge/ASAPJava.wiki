* [Concepts (P4P versus P2P)](#concepts)
* [ASAP Peer](#asap-peer)
  * [Message structure](#message-structure)
  * [Send a message](#send-a-message)
  * [Receive messages](#receive-messages)
* [Java ASAP Peer and Tests](#java-asap-peer-and-tests)
  * [Examples](#examples)
* [Implement an Android ASAP application](https://github.com/SharedKnowledge/ASAPAndroid/wiki/Implement-an-Android-ASAP-application)

# Concepts
The most important element this library is the **ASAP Peer**. 

Peers can meet. We call it an [encounter](../ASAP-Session). In technical terms: Both peers get a communication channel which can be based on Bluetooth, Wifi-direct, LoRa or I2P or whatsoever. A peer will run an ASAP session on this channel.

**ASAP does not require Internet access** as (nearly any) P2P network. It has even less requirements on the underlying protocol. Any connection will do. ASAP can be used to implement P2P applications, even a digital currency. We work on that in other projects.

Application developers do not have to care about session management or establishing connections. Projects like [ASAPAndroid](https://github.com/SharedKnowledge/ASAPAndroid/wiki) support different platforms. This little developer guide is mean to support you in writing an ASAP based application. It will also explain how to test and finally to deploy it.

I prefer the term **peer for peer (P4P)** systems to describe ASAP applications in particular and decentralized ad-hoc based applications in general. P2P systems are (nearly always) Internet overlay networks. P2P systems have a pre-defined structure. Peer can join and leave but the structure remains. Peers have to know other peers and require the underlying Internet to function. 

ASAP peers are different. The can start without knowing other peers. Your application code describes what peer have to do during an encounter. Your code make a peer react. Your code is **for** the peer instead using an existing P2P network. ASAP peer do not simply reply **to** peers or offers services **to** peers. ASAP peer can show different reactions depending on the encountered peer. An ASAP peer reaction is created **for** this peer in this given context. It is more a **for** than a **to** - a **P4P system**.

P2P systems already define a structure, a protocol and require Internet access. P4P ASAP applications can define their own structure (or even non) and choose their own network. They can even switch networks. That makes them more flexible. ASAP app using ad-hoc networks only do not need any further communication infrastructure. The only apps that would instantly work when we set foot on e.g. Mars.

# ASAP Peer
An [ASAPPeer](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPPeer.html) can send and receive messages. Message exchange is performed asynchronously. You application can produce a message which is delivered as-soon-as-possible – in other words: Whenever a peer encounter happens.

You application logic will mostly rely on two methods only: send and receive a message.

## Message structure
An ASAP message has up to four parameters:
1. content (a byte array - mandatory)
2. format / application name (string, mandatory)
3. uri (string, optional)
4. recipient list (optional - and not recommend in most cases, see discussion below)

Content is solely your responsibility. Your application runs in more than one peer. Your peers exchange messages during their encounter. You can sent whatever you like. 

There s a growing number of ASAP applications. Have a look for inspirations in e.g.

- end-to-end secure chat (SharkNet2 - working on that now)
- [public key infrastructure](https://github.com/SharedKnowledge/ASAPCertificateExchange/wiki)

The **format** distinguishes messages from you application from others. E.g. smartphones met and establish a Bluetooth connection. There could be an ASAP app on both devices but not necessarily the same. An ASAP peer would simply drop ASAP messages with an unknown format unless you explicitly declare otherwise. Two different ASAP app would briefly exchanges messages just to find out that they have nothing to say to each other and cease communicating.

A **uri** helps to separate different message types within your application from each other. In a chat, there are message to set up a new discussion topic. Another message is used to post a message. A PKI will exchange certificates but also public key in the first place. This parameter is optional and there is not need if your application has only one message type.

**Recipient list** is to be seen as a filter at layer 2. A peer would only deliver a message to peers in the list if that option is used. In most cases, that is not what we need. ASAP is meant to work on ad-hoc networks. ASAP is a routing protocol. ASAP can route message over several other peers to its destination. 

A recipient list limits this routing to a dedicated number of peers. Even more painful. You had to synchronize this list of possible peers within your peer network. This could be a very powerful feature, though. Compared with Internet: You would define a list of trusted IP routers. Your data packages would only be routed over known devices. Evesdropping becomes close to impossible when you do it right. A lot of maintainance is the price for such high security application. (I think, it is worth the effort but we are not yet on it.)

Encrypting and signing messages is a better choice in most cases.

## send a message
[sendASAPMessage](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPMessageSender.html#sendASAPMessage-java.lang.CharSequence-java.lang.CharSequence-byte:A-) is used to send a message, e.g. like this:

```java
public static final String FORMAT = "application/x-YOUR_APP_FORMAT";
public static final String MESSAGE_URI = "YOUR_APP://message";

...

ASAPPeer yourPeer = ..; // how to get a ASAP peer object is explained later.

// just an example: send current time, peer name and a message
ByteArrayOutputStream baos = new ByteArrayOutputStream();
DataOutputStream daos = new DataOutputStream(baos);

// write time
daos.writeLong(System.currentTimeMillis());
// write peer name
daos.writeUTF(yourPeer.getPeerName().toString());
// a message
daos.writeUTF("Hi there.");

// convert to byte[]
byte[] yourMessageContent = baos.baos.toByteArray();

// send message
yourPeer.sendASAPMessage(FORMAT , MESSAGE_URI , yourMessageContent);
```
This message is now stored with your peer on it local machine (e.g. smartphone). It will delivered to any other peer that uses the same format. This message is only sent once to each peer. ASAP application developers have not to bother when and over what communication channel that message exchange is actually done.

## receive messages
One _A_ in ASAP stands for _asynchronous_. Message are sent and received asynchronously. You application has to implement an [ASAPMessageReceivedListener](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPMessageReceivedListener.html) which has to be registered with a peer.

```java
YourASAPMessageReceivedListener implements ASAPMessageReceivedListener {
@Override
public void asapMessagesReceived(ASAPMessages messages) throws IOException {
    Iterator<byte[]> msgIter = messages.getMessages();

    // you could check uri, e.g. to figure out what chat is addressed, what running game, what POS offering...
    CharSequence uri = messages.getURI();

    switch(uri) {
    case MESSAGE_URI: // deserialize messages
            // can be a number of message with same uri
            Iterator<byte[]> msgIter = message.getMessages();
            while(msgIter.hasNext()) {
                byte[] yourMessageContent = msgIter.next();
                // deserialize your message and do something with it
                ByteArrayInputStream bais = new ByteArrayInputStream(yourMessageContent);
                DataInputStream dais = new DataInputStream(bais);

                // read time
                long time = dais.readLong();
                // write peer name
                String otherPeer = dais.readUTF();
                // read your message content
                String message = dais.readUTF();

                // here could be more sophisticated code
                System.out.println(
                    "time: " + time + " | " + 
                    "sender: " + otherPeer + " | " + 
                    "message: " + message); 
        };
        break;
    case ... : ...
    }
}       
```

A listener object must be instantiated and registered somewhere in your application, e.g. like this
```java
ASAPMessageReceivedListener listener = new YourASAPMessageReceivedListener();
yourPeer.addASAPMessageReceivedListener(FORMAT, ASAPMessageReceivedListener listener)
```
You might wonder what the first parameter (```FORMAT```) is good for. Applications can be made up of several sub applications. A chat application for instance can obviously display messages. It could also exchange peer (contact) informations. It can be (and usually is) a good idea to implement such clearly different parts of an application as different application components. Each component would have its format and own listener. All those listeners would subscribe with the same peer, though. The format parameter allows the peer to tell the listeners apart.

This library supports component based development. This topic is not discussed here but there [TODO].

# Java ASAP Peer and Tests
There are three implementations of the ASAPPeer interface in this library.

## ASAPPeerMock
This class can be used for testing purposes. It simulates the ASAP protocol. Following code explains its usage.

```java
// create to mock object
ASAPPeerMock aliceMockPeer = new ASAPPeerMock("Alice");
ASAPPeerMock bobMockPeer = new ASAPPeerMock("Bob");

// make it clear: The mock class implements ASAPPeer interface
ASAPPeer alicePeer = aliceMockPeer;
ASAPPeer bobPeer = bobMockPeer;

// send an asap message (we have not yet encountered another peer)
alicePeer.sendASAPMessage(YOUR_APP_NAME, YOUR_URI, serializedData);

// simulate encounter
aliceMockPeer.startEncounter(bobMockPeer);
```
Two mock objects are created. Your application logic can work with those objects. They implement ASAPPeer. An encounter is simulated though. The ```startEncounter``` is provided by the mock classes and - of course - not by the ASAPJava interface. This class has no means to store data. Destroying the object destroys all data with it. That is a good feature for a test.

## ASAPPeerFS
[ASAPPeerFS](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPPeerFS.html) fully implements ASAPPeer. It is the _real_ peer implementation that uses the whole ASAP protocol stack etc. It is used on both service and application side in the [ASAPAndroid](https://github.com/SharedKnowledge/ASAPAndroid/wiki) library.

You can and should test your application with this class. It would test the overall protocol stack. We strongly suggest to make intensiv testing on Java before running tests on e.g. Android. This will spare a lot of time. Promised.

There are native support of ad-hoc networks in Java, though. We can simulate an encounter with TCP, though. We provide a helper class for that task.

## ASAPTestPeerFS
[ASAPTestPeerFS](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/apps/testsupport/ASAPTestPeerFS.html) extends [ASAPPeerFS](http://www.sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPPeerFS.html) by adding simulation of an encounter based on TCP. 

Well, simulation sound to much like mocking. It is not. A TCP connection provides Input and OutputStream as a Bluetooth connection e.g. on an Android phone. There is no difference. A TCP connection from and to localhost is maybe the most imagineable connection, though. But that is what we need for testing: This class brings together the whole ASAP library with your application code and a most reliable connection.

Failure in those tests have their reasons either in your code or due to a bug in this library. TCP won't be the problem. The world is more complex when moving to real Ad-hoc networks. Do extensive testing with your application and this lib and go to e.g. Android afterwards.

```java
Collection<CharSequence> formats = new ArrayList<>();
formats.add(YOUR_APP_NAME);
ASAPTestPeerFS aliceSimplePeer = new ASAPTestPeerFS("Alice", formats);
ASAPTestPeerFS bobSimplePeer = new ASAPTestPeerFS("Bob", formats);

// make it clear: This class implements ASAPPeer interface
ASAPPeer alicePeer = aliceSimplePeer;
ASAPPeer bobPeer = bobSimplePeer;

// send an asap message (we have not yet encountered another peer)
alicePeer.sendASAPMessage(YOUR_APP_NAME, YOUR_URI, serializedData);

// perform TCP encounter
aliceSimplePeer.startEncounter(7654, bobSimplePeer);
```
Two objects are create labelled Alice and Bob. Again, we make clear that those object implement the ASAPPeer interface which should be used by your application. An ASAP message is sent which is just an example. Finally, an encounter is performed.

That is not a mock. It is real test. A TCP connection is created. Both peers get access to this connection and perform an ASAP session. It uses the full ASAProtocol stack. Nothing is mocked.

We strongly suggest:
* Your application logic should only use the ASAPPeer interface (that’s a must)
* Test your code with the Mock class (that’s optional)
* Test your code with ASAPTestPeerFS (that’s a must again)

Your code can easily used in environments supporting Bluetooth etc. (like Android) if you follow those rules. You can be sure, that any further problem would be caused by the layer 2 protocols like Bluetooth if you tested your application thoroughly with  ASAPTestPeerFS.

## Examples
Test examples and template code for usual peer behaviour can be found in the [mockAndTemplates package](https://github.com/SharedKnowledge/ASAPJava/tree/master/test/net/sharksystem/asap/mockAndTemplates). Read the code before you start implementing. Will spare you a lot of time. Promised!

# Implement an Android ASAP app
Follow the instruction on [Implement an Android ASAP application](https://github.com/SharedKnowledge/ASAPAndroid/wiki/Implement-an-Android-ASAP-application) if you want to use your ASAP code on Android.