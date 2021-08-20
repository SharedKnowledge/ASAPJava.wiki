There is a lot talking about our _ASAP encounter_. It is quite prosaic on developer level. There is an interface 
[ASAPConnectionHandler](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPConnectionHandler.html) that defines variants that defines variants of a single method. Here is the full version. Variants just use defaults.

```java
public interface ASAPConnectionHandler {
...
    ASAPConnection handleConnection(
        InputStream is, OutputStream os, 
        boolean encrypt, boolean sign,EncounterConnectionType connectionType,
            Set<CharSequence> appsWhiteList, Set<CharSequence> appsBlackList
    ) throws IOException, ASAPException;
```