[SharkPeerBasic](http://sharksystem.net/asap/javadocSharkPeer/net/sharksystem/SharkPeerBasic.html) is an interface. 
It describes several functions which are added to an ASAPPeer. First of all, an instance of ASAPPeer can be retrieved by calling ```getASAPPeer()  ```
An instance might not yet be set or it is not properly initialized. An exception is thrown in those cases.

# Extra data
Key value pair can be added and retrieved to a SharkPeer instance by calling ```putExtra(CharSequence, byte[])``` and ```getExtra(CharSequence)```. This concept does not require any further detailed explanations. Arbitrary byte arrays can be stored with a key with this SharkPeer. These functions only work if an ASAPPeer instance is set.

# Comparision
Two peer can be compared by calling ```samePeer()```. It returns true if both peer have the same ID. This functions only works if an ASAPPeer instance is set.

# Get an instance
You should be careful if you are going to work with this basic interface instead of the fully-fleshed [SharkPeerFS](https://github.com/SharedKnowledge/ASAPJava/wiki/SharkComponent#setup-shark-peer). You are warned. Let’s proceed.

There are three constructors. Two of them are only useful inside the developer framework. One can be of help under some circumstances, though. You wrap a SharkPeer around an ASAPPeer. 

```java
ASAPPeer asapPeer = ...; // created before
SharkPeerBasic = wrapper = SharkPeerBasicImpl(asapPeer);
wrapper.putExtra("KEY", "value".getBytes());
```
You cannot manage components with this instance. You can work with extra data and manage hubs. 
