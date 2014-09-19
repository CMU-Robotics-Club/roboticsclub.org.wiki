The Transport layer is responsible for delivering messages from one project to another.  In order for a message to be valid to the transport layer it must contain the fields

* to - ID of the destination project
* message - JSON

This is all the transport layer enforces.  The server is only aware of the transport layer and not the [[Application Layer]] which lies above this layer and enforces how projects should communicate between each other.