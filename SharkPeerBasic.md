[SharkPeerBasic](http://sharksystem.net/asap/javadocSharkPeer/net/sharksystem/SharkPeerBasic.html) is an interface. 
It describes several functions which are added to an ASAPPeer. First of all, an instance of ASAPPeer can be retrieved by calling ```getASAPPeer()  ```
# ASAPPeer 
An instance might not yet be set or it is not properly initialized. An Exception is thrown in those cases.

# Extra data
Key value pair can be added and retrieved to a SharkPeer instance by calling ```putExtra(CharSequence, byte[])``` and ```getExtra(CharSequence)```. This concept does not require any further detailed explanations. Arbitrary byte arrays can be stored with a key with this SharkPeer.