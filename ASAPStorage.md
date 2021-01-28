Each ASAP application keeps its data in an [ASAPStorage](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPStorage.html).

There is not need for ASAP application to access those storages at all. On the contrary, it is a really good idea to build an ASAP application that uses this library only as it was planned to be: a message routing protocol.

Nevertheless, messages are stored. And sometimes it might be easier or requires less resource to just access those messages instead of keeping a copy in an application specific database. We cannot make that decision but provide a documentation. 


[TODO]