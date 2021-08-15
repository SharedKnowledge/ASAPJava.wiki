We have seen how ASAP helps to disseminate messages of  your application. Now, we are going to discuss how those messages can be encrypted and signed. Encryption avoids others than the expected receiver to read the message. Signing proofs senders’ identity.

There are two kind of communication in distributed systems like ASAP. Two ASAP peers exchange messages during an encounter. (That can be different by using multicast protocols for an encounter. In that case, more than two peers would meet. We leave this discussion with a two peer encounter. The general idea is the same.)

Those two peers are not necessarily creator or receiver of a message. Your application on another (third) peer might have created that message which is meant to reach an additional (forth) peer or even a number of peers. The first two peers do the routing (for which they deserve thankfulness.)

We call the connection between the first two peers a _point-to-point connection_. (We avoid the abbreviation P2P to avoid confusion with Peer-to-Peer). This message exchange can be encrypted and signed to prevent eavesdropping, ensures peers’ identity and prevents message change. You do not have to anything but switch it on, see chapter settings.

Message exchange between our third and forth peer is called _end-to-end (E2E) communication_. A sender creates a message and can sign it. Any receiver can verify (or not) senders identity. A sender can also encrypt the whole message. In that case, no peer but the receiver would be able to read this message. You have to do this. This chapter shows how.

# Helping classes
There are two classes that help: [ASAPCryptoAlgorithms](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/crypto/ASAPCryptoAlgorithms.html) provides cryptographic algorithms. [ASAPKeyStore](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/crypto/ASAPKeyStore.html) provide the necessary keys. We discuss usage first. Setting up an ASAPKeyStore is discussed later.

# Signing / Verifying
Your application messages will most probably have several parts, see [chapter about message serialization](./SerializedMessages). A signatur is just an additional part of your message.

## signing

```java
byte[] yourMessage = ... // already created with all parts
ASAPKeyStore asapKeyStore = ... // we see later how to get this reference.
// sign it
byte[] signature = ASAPCryptoAlgorithms.sign(content, asapKeyStore);

// compose a new message with your content and the signature
baos = new ByteArrayOutputStream();
// add your message content
ASAPSerialization.writeByteArray(content, baos); 
// add signature
ASAPSerialization.writeByteArray(signature, baos);
// attach signature to message
byte[] signedContent = baos.toByteArray();

// send signedContent as ASAP message..
```
There is nothing really new in this code, except the signing: ```ASAPCryptoAlgorithms.sign(content, asapKeyStore)```. It is as simple as that. ```sign``` is a static method. It requires the content which is to be signed and a reference to our key store. It produces a signature. Signature and your content are combined and voilà - you can send a signed message into your ASAP based P2P network.

## verifying
Peer receive messages. Signed message can be verified. The following code illustrates how:

```java
byte[] signedContent = .. // took content it out from received ASAP message

// split message and signature
ByteArrayInputStream bais = new ByteArrayInputStream(tmpMessage);
byte[] yourMessage = ASAPSerialization.readByteArray(bais);
byte[] signature = ASAPSerialization.readByteArray(bais);

// sender - a peerID
String senderID = ..; // discussion - see text below

// verify
boolean verified = ASAPCryptoAlgorithms.verify(
    signedContent , signature, senderID, asapKeyStore);
```
The first lines are no surprise: We split out message again into your actual message and its signature. We are on receivers’ side now. There is a message from another peer and we plan to verify that signature. We need to now who the sender was. We need its id.

Where to get it? It depends on your application. In most case, you message would contain a sender ID. In that case, you would simply take it out of your message. You could also put sender ID into each ASAP message uri. The uri is part of each ASAP message and is e.g. known in your message received listener. It is your job but can easily be solved.

The actual verification is done in the last line. This call can produce a ```false``` in two cases: 
* Receiver has not got senders' public key (yet). There is no chance to verify the signature without it.
* This message was not signed by the sender.

We can rule out the first option:

```java
try {
    asapKeyStore.getPublicKey(senderID);
    // we have got the key. 
}
catch(ASAPSecurityException e) {
    // there is no key - we cannot verify
}
```
Receivers' key store can provide senders' public key or not. With a public key, a failed verification would proof a tempered message. Sending peer was not what it claimed to be. You cannot decide without a public key.

The situation is clear if ```verify``` produces ```true```. Senders' identity is verified.

# encrypting / decrypting
Encryption is an algorithm that takes an array of bytes (e.g. your message) and a key.  It produces an array of bytes. That product does not give any hint of the original message. Decryption is another algorithm takes that array of bytes and a key. It produces the original message.

The key is interesting. In this context, we can distinguish two general encryption classes: symmetric and asymmetric. The first needs only one key, the later requires two. Both have their pros and cons. 

Symmetric encryption is a lot faster and easier to program. We have to find a way to transmit the key from sender to receiver in a secure way. Asymmetric encryption requires two key: One (receivers’ public key) is taken for encryption. Receiver takes its private key to decrypt the message. We need some kind of public key infrastructure (PKI) to disseminate public key. Good new: We have got one in the ASAP universe: See our [SharkPKI](https://github.com/SharedKnowledge/ASAPCertificateExchange/wiki) component.

It proofed useful to combine both technologies: We produce a symmetric key for message encryption. This symmetric key is encrypted by receivers’ public key. We call this an encrypted message package. It can easily be produced.

## encrypting
```java
byte[] yourMessage = ... // produced from your application
CharSequence receiverID = ... // message is encrypted for a receiver
// produce encrypted package
byte[] yourEncryptedMessage = 
    ASAPCryptoAlgorithms.produceEncryptedMessagePackage(message, receiverID, asapKeyStore);

// send signedContent as ASAP message..
```
Any details are hidden from you. You can [check the code](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/net/sharksystem/asap/crypto/ASAPCryptoAlgorithms.java) if you like. It is free and open.

## decrypting
A receiver can (try to) decrypt such a package.

```java
byte[] receivedMessage = ... // got this from another peer
// produce a package object from received message
ASAPCryptoAlgorithms.EncryptedMessagePackage
    encryptedMessagePackage = ASAPCryptoAlgorithms.parseEncryptedMessagePackage(receivedMessage);

// decrypt it
byte[] yourMessage = 
        ASAPCryptoAlgorithms.decryptPackage(encryptedMessagePackage, asapKeyStore);
```
Decryption fails if this peer is not receiver of the package. It can also fail if sender did not used to public key associated with receivers’ private key. We discuss those topic in our PKI project.

A package can tell its expected receiver, though.
```java
CharSequence receiver = encryptedMessagePackage.getRecipient();
```
## Combine signing and encryption
Messages can be signed an encrypted. We strongly suggest to sign first and encrypt this signed message afterwards. Receivers would decrypt first and verify senders’ identity in a second step.

It is the same code. An running example can be found in our [InMemoSharkMessage class](https://github.com/SharedKnowledge/SharkMessenger/blob/master/src/net/sharksystem/messenger/InMemoSharkMessage.java).

# ASAPKeyStore
Basis of all described algorithms are a key store. It provides public and private key. It is somewhat useless without a system that exchanges 
public keys. That is what we call a public key infrastructure. There is only one good advice: Use our SharkPKI component if you plan do use security algorithms. Get familiar with our [SharkComponent](./SharkComponent) concept and our [SharkPKI](https://github.com/SharedKnowledge/ASAPCertificateExchange/wiki) project.

Nevertheless, you can test your application without including a PKI. Examples can be found in our crypto test package, see
[CryptoUsage](https://github.com/SharedKnowledge/ASAPJava/blob/master/test/net/sharksystem/asap/crypto/CryptoUsage.java)

# TODO

## Point-to-point security
An [ASAP session](./ASAP-Session) is initiated when ASAP peers encounter each other. ASAP protocol data units are transmitted during that session from one peer to another. We call it a _point-to-point_ connection. PDUs are not encrypted or signed per default. Maybe it is not even necessary. It depends on the used protocol. If you find you protocol safe enough, you can avoid any additional security settings.

Switching signing and encryption on is simple:
```java
ASAPPeer alicePeer = ... // was created somewhere 
alicePeer.getASAPCommunicationControl().setSendEncryptedMessages(true);
alicePeer.getASAPCommunicationControl().setSendSignedMessages(true);
```

There are four setting. You can choose to send signed and/or encrypted PDUs. You need access the ```ASAPCommunicationSetting``` set encryption and or signing on or off. Both are switched on in our example.

Any PDU issued by ```alicePeer``` would now be signed and encrypted. Signing works anytime if the security environment had been setup accordingly. The PDU would be signed with Alice’ private key. This signature is attached to the ASAP message.

Encryption can fail if ```alicePeer``` has no public key of the recipient. That is the peer with which Alice has running ASAP session. Nothing would happens in that case. Alice would not send any data.

Peers can define that they only accept signed or encrypted PDUs.
```java
alicePeer.getASAPEnginePermissionSettings().setReceivedMessagesMustBeEncrypted(true);
alicePeer.getASAPEnginePermissionSettings().setReceivedMessagesMustBeSigned(true);
```
Encryption works anytime if the security environment had been setup accordingly and sender used the valid public key of Alice.

```alicePeer``` would only process PDUs which encrypted and the signature can be verified. Verifying can fail for two reasons: ```alicePeer``` has a public key of the encountered peer but cannot verify the signature. In that case, the sender cheats about its identity or ```alicePeer``` has a wrong public key. Second reason is a missing public key on ```alicePeer``` side. Either way, the PDU is not processed.

