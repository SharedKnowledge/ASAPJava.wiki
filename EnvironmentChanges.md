We already know the [ASAPMessageReceivedListener](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPPeer#message-received-listener).

There are other listeners:
* [ASAPEnvironmentChangesListener](#asapenvironmentchangeslistener)
* [ASAPChannelContentChangedListener](#asapchannelcontentchangedlistener)

# ASAPEnvironmentChangesListener
The [ASAPEnvironmentChangesListener](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPEnvironmentChangesListener.html) interface has got a single method.

```java
void onlinePeersChanged(Set<CharSequence> peerList);
```
Applications interested in those changes have to implement and register a listener. 

[DiscoverPeerAndStartEGChat](https://github.com/SharedKnowledge/ASAPJava/blob/master/test/net/sharksystem/asap/mockAndTemplates/DiscoverPeerAndStartEGChat.java) implements this usage in an example.

```java
private class YourApplication implements ASAPEnvironmentChangesListener /*, .. */ {
private Set<CharSequence> knowPeers = new HashSet<>();

@Override
public void onlinePeersChanged(Set<CharSequence> peerList) {
    // peer list has changed - maybe there is a new peer around
    for(CharSequence maybeNewPeerName : peerList) {
        CharSequence newPeerName = maybeNewPeerName;
        for (CharSequence peerName : this.knowPeers) {
            if(maybeNewPeerName.toString().equalsIgnoreCase(peerName.toString())) {
                newPeerName = null; // not new
                break; // found in my known peers list, try next in peerList
             }
         }
         if(newPeerName != null) {
             // found one - enough for this example
             this.doSomethingWith(newPeerName); // example
             break;
          }
    }
} // method
} // class
```
This class keeps a list of peers as member (```knowPeers ```). The listener method is called whenever a change of connections occurs. The algorithm looks for a peer that is not known yet. A method is performed for the first not yet known peer (```doSomething()```). A message is sent in this example. 

Let the [complete example](https://github.com/SharedKnowledge/ASAPJava/blob/master/test/net/sharksystem/asap/mockAndTemplates/DiscoverPeerAndStartEGChat.java) run.

A listener is registered with a ASAPPeer.

```java
private class YourApplication implements ASAPEnvironmentChangesListener /*, .. */ {
...
    ASAPPeer peer = ..;
    // object itself implements this listener interface.
    peer.addASAPEnvironmentChangesListener(this);
```
The object implements the interface itself in this case.

# ASAPChannelContentChangedListener
Your application can subscribe with an object that implements [ASAPChannelContentChangedListener](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPChannelContentChangedListener.html).

Your listener is informed about newly arrived message by a call of this method:
```java
void asapChannelContentChanged(CharSequence format, CharSequence uri, int era) 
```

What is the difference to ASAPMessageReceivedListener? There are no message is either parameter but very specific description where to find new messages in the ASAPStorage. This listener comes in handy for application how make use of [ASAPStorage](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPStorage). A messenger like application has no need for its own persistent storage. It can directly use ASAPChannels. It just needs to be informed about a change in a channel to update a user interface. In most cases, format and uri are fully sufficient information.