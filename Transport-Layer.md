The Transport layer is responsible for delivering messages from one project to another.  It encompasses the authentication protocol (HTTP Headers) and some constraints on the data sent.  In order for a message to be valid it must contain the fields

* to - ID of the destination project
* message - JSON

This is all the transport layer enforces.  The server is only aways of the transport layer and not the [[Application Layer]] which lies above this layer and enforces how projects should communicate between each other.