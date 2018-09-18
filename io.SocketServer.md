## io.SocketServer
The `agutil.io` module includes the class `SocketServer`.
`SocketServer` instances provide a simple interface to listen for and accept incoming connections as `Socket` objects.

##### API
* SocketServer(port, address='', queue=3) _(constructor)_
  Begins listening for connections on _port_.  If _address_ is specified, only connections to that specific address will be accepted
  (in the case for systems with multiple addresses).
  _queue_ defines how many incoming connections will be queued to be accepted before new connections are rejected

* SocketServer.accept(_socket\_type_=`agutil.io.Socket`, \*\*_kwargs_):

  Blocks until an incoming connection is established, then returns an object for the incoming connection of type
  _socket\_type_. The type defaults to `agutil.io.Socket`. Any _kwargs_ are sent to the constructor of the
  returned socket.

* SocketServer.close()
  Closes and unbinds the socket.  Note that the underlying TCP connection will linger for a few seconds before closing.