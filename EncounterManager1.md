Instances of [EncounterManager](https://github.com/SharedKnowledge/ASAPJava/wiki/EncounterManager1) wrap ASAPConnectionHandler.

The following code is taken from unit test connectAliceAndBobWithEncounterManager_Preferred in [ConnectPeers](https://github.com/SharedKnowledge/ASAPJava/blob/master/src/test/java/howto/ConnectPeers.java).

```java
// peer alice in its role as connection handler
ASAPConnectionHandler alice = new ASAPPeerFS(TestConstants.ALICE_ID, aliceFolder, formats);

// create an encounter manager for peer alice
ASAPEncounterManager aliceEncounterManager = new ASAPEncounterManagerImpl(alice);

InputStream is; 
OutputStream os;
// lets assume a connection is established
//..

// create stream pair object
StreamPair newStreamPair = StreamPairImpl.getStreamPair(is, os);

// ask manager to handle new connection / encouter
aliceEncounterManager.handleEncounter(newStreamPair, EncounterConnectionType.INTERNET);
```


In this version, the encounter manager on



Peers are no longer directly asked to handle new connections but an encounter manager is. 



* It observers connections. Connections are considered _idle_ if no data exchanged over a given period of time. This time can explicitly set with another constructor: ```new ASAPEncounterManagerImpl(alice, 100)```. Now, a connection is closed if no data exchanged during 100 milliseconds. 

* It prevents peers beeing connections from _flickering_. 
