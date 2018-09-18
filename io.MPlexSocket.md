## agutil.io.MPlexSocket
This class provides the same interface as `agutil.io.QueuedSocket` but does so without
the use of background threads. It is meant to serve as a drop-in replacement, but
due to the significance of the change, it was written as a new class.
`agutil.security.SecureSocket` now derives from this class

##### API
* MPlexSocket(_address_, _port_, _logmethod_=`agutil.DummyLog`): _(Constructor)_

  Constructs a new `agutil.io.MPlexSocket`. _address_ and _port_ are used to establish a connection to a remote socket.
  _logmethod_ specifies a logging object to use (it defaults to `agutil.DummyLog`), but may also be an `agutil.Logger` instance or a
  bound method returned by `agutil.Logger.bindToSender()`

* MPlexSocket.close():

  Closes the socket

* MPlexSocket.flush():

  This is a no-op added for compatability with the `agutil.io.QueuedSocket` api

* MPlexSocket.use\_timeout(_t_): _(Context Manager)_

  This function returns a context manager which sets the socket timeout to _t_ when entering, and resets it to its previous value when exiting.
  _t_ may be a positive number of seconds or `None`

* MPlexSocket.send(_message_, _channel_=`'__orphan__'`):

  Sends _message_ over the specified _channel_. If the _channel_ argument is omitted, it sends it over a default channel.
  Channel names **cannot** contain the carrot character (`^`, ascii 94), which is used as a delimiter for encoding the channel name.

* MPlexSocket.recv(_channel_=`'__orphan__'`, _decode_=`False`, _timeout_=`None`):

  Attempts to receive a message from the specified _channel_, or blocks until a message is available. If _decode_ is `True`, the byes object will be decodes into a string when returned. If a _timeout_ is specified and not `None`, the method will block for at most approximately _timeout_ seconds, then raise a `socket.Timeout` exception.