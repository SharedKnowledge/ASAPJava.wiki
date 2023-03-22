Instances of [EncounterManager](https://github.com/SharedKnowledge/ASAPJava/wiki/EncounterManager1) wrap ASAPConnectionHandler.

The following code is taken from unit test connectAliceAndBobWithEncounterManager_Preferred in [ConnectPeers](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/test/java/howto/ConnectPeers.java).

```java
// peer alice in its role as connection handler
ASAPConnectionHandler alice = new ASAPPeerFS(TestConstants.ALICE_ID, aliceFolder, formats);

// create an encounter manager for peer alice
ASAPEncounterManager aliceEncounterManager = new ASAPEncounterManagerImpl(alice);
```

