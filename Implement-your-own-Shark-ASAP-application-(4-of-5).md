# Step 4: Implement and test
There are German video explaining [a) testing with ASAP](https://mediathek.htw-berlin.de/album/video/Mobile-P2P-Apps-entwickeln-mit-ASAP-Shark-Grundlagen-ASAPJava-SharkPeer/a0bd28f604bfd6cd0bb3d28329bdcc75/278) and [b) adding your code to an Android app](https://mediathek.htw-berlin.de/album/video/Mobile-P2P-Apps-entwickeln-mit-ASAP-Shark-ASAPAndroid/eef2b6ae029748a79dba12faeb17668b/278).

Software must be tested. Full stop. No exceptions. Fortunately, we can follow / copy / adopt existing tests. We assume, you implement a SharkComponent. Good choice! Have a look into our [test case in project SharkPeer](https://github.com/SharedKnowledge/SharkPeer/blob/master/tests/net/sharksystem/SharkComponentTests.java). That test case is explained in more detail in this section.

## Setup a Shark component

