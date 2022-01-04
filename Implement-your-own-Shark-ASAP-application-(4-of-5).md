# Step 4: Implement and test
There are German video explaining [a) testing with ASAP](https://mediathek.htw-berlin.de/album/video/Mobile-P2P-Apps-entwickeln-mit-ASAP-Shark-Grundlagen-ASAPJava-SharkPeer/a0bd28f604bfd6cd0bb3d28329bdcc75/278) and [b) adding your code to an Android app](https://mediathek.htw-berlin.de/album/video/Mobile-P2P-Apps-entwickeln-mit-ASAP-Shark-ASAPAndroid/eef2b6ae029748a79dba12faeb17668b/278).

Software must be tested. Full stop. No exceptions. Fortunately, we can follow / copy / adopt existing tests. We assume, you implement a SharkComponent. Good choice! Have a look into our [test case in project SharkPeer](https://github.com/SharedKnowledge/SharkPeer/blob/master/tests/net/sharksystem/SharkComponentTests.java). That test case is explained in more detail in this section.

## Setup your Shark component
Setting up your component is not our business, though. There is a only a sketch of a real component in our tests case. That is the [setupComponent()](https://github.com/SharedKnowledge/SharkPeer/blob/f0d18d93f2bfc1f738f5d26c7092ffd38be14214/tests/net/sharksystem/SharkComponentTests.java#L42) method:

```java
private YourComponent setupComponent(SharkPeer sharkPeer) throws SharkException {
    // give peer anything that is needed to create your component
    sharkPeer.addComponent(new YourComponentFactory(), YourComponent.class);
    // force peer to create your component
    YourComponent yourComponent = (YourComponent) sharkPeer.getComponent(YourComponent.class);
    // return the object reference of your component
    return yourComponent;
}
```
A SharkPeer object is before setting up your component. This object comes as parameter. Remaining lines are already explained in a previous section. You add your component to the peer by creating a factory object.  You can now force the peer to create an object of your component. This method simply returns this object reference. 

Pretty simple. No hidden tricks.

## Setup a Shark peer
Have a look at our [sendAMessage() test case](https://github.com/SharedKnowledge/SharkPeer/blob/f0d18d93f2bfc1f738f5d26c7092ffd38be14214/tests/net/sharksystem/SharkComponentTests.java#L53). 

```java
    SharkTestPeerFS.removeFolder(ALICE_ROOTFOLDER);
    SharkTestPeerFS aliceSharkPeer = new SharkTestPeerFS(ALICE, ALICE_ROOTFOLDER);
```
We remove a folder first. That's helpful in automated tests. That is no good idea in a real application. You would remove anything that was kept by our peer. Any message, any setting and memory of eras would be gone. Good for tests.

We create a SharkPeer in the second line. Actually, we create an instance of SharkTestPeerFS which is a subclass of  SharkPeerFS. This test class adds just a few methods which come in handy for automated tests. All other Shark and ASAP related methods are derived from the real SharkPeer implementation. That is not a variant of mocking. You actually test your application with the real SharkPeer implementation.

Rule: Use SharkTestPeerFS instances in your tests. Use instances of  SharkPeerFS in your application.

## Setup your test
We have got a shark peer object. We can initialize your component now. Most applications need a listener. We produce one and add it as listener. You should do the same with your listener.

```java
    YourComponent aliceComponent = this.setupComponent(aliceSharkPeer);
    ExampleYourComponentListener aliceListener = new ExampleYourComponentListener();
    aliceComponent.subscribeYourComponentListener(aliceListener);
```

