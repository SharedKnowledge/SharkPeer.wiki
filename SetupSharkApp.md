# SharkPeer
All component are initialized. Now, we need to bring them together with our ASAP peer that actually sends and receives messages. 

[SharkPeer](http://sharksystem.net/asap/javadocSharkPeer/net/sharksystem/SharkPeer.html) extends [ASAPPeer](http://sharksystem.net/asap/javadoc/net/sharksystem/asap/ASAPPeer.html) to make let it run in our component based infrastructure.

* provide component factories
* create a peer
* add components to the peers
* start the system.

It could look like this: