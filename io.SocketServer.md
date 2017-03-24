## io.SOCKETSERVER
The `agutil.io` module includes the class `SocketServer`.
`SocketServer` instances provide a simple interface to listen for and accept incoming connections as `Socket` objects.

##### API
* SocketServer(port, address='', queue=3) _(constructor)_
  Begins listening for connections on _port_.  If _address_ is specified, only connections to that specific address will be accepted
  (in the case for systems with multiple addresses).
  _queue_ defines how many incoming connections will be queued to be accepted before new connections are rejected

* SocketServer.accept()
  Blocks until an incoming connection is established, then returns a `Socket` object for the incoming connection

* SocketServer.close()
  Closes and unbinds the socket.  Note that the underlying TCP connection will linger for a few seconds before closing.