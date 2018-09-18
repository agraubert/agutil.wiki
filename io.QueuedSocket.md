**Deprecation Notice**: `agutil.io.QueuedSocket` is deprecated in favor of [agutil.io.MPlexSocket](https://github.com/agraubert/agutil/wiki/io.MPlexSocket)
## io.QueuedSocket
The `agutil.io` module includes the class `QueuedSocket` which wraps a regular `agutil.io.Socket` class.
`QueuedSocket` instances are designed to allow multiple threads to utilize the same socket by dividing data across multiple channels.
The `.send()` and `.recv()` methods now take an (optional) additional _channel_ argument compared to the methods on a regular `agutil.io.Socket` instance (API below).  `.send()` and `.recv()` will send and receive data across the specified channel.

##### API
* QueuedSocket(_address_, _port_, _logmethod_=`agutil.DummyLog`) _(Constructor)_

  _address_ and _port_ are used to establish a connection to a remote socket.
  _logmethod_ specifies a logging object to use (it defaults to `agutil.DummyLog`),
  but may also be an `agutil.Logger` instance or a bound method returned by
  `agutil.Logger.bindToSender()`.

* QueuedSocket.send(msg, channel='\_\_orphan\_\_')
  Sends a message over the specified _channel_.  If the _channel_ argument is omitted, it is sent over a default channel.  Channel names **cannot** contain the pipe character ('|', ascii 124), which is used as a delimiter for encoding the channel name into transmissions

* QueuedSocket.recv(channel='\_\_orphan\_\_', decode=False, timeout=None)
  Receives a message from the specified _channel_, or blocks until a message is available.  If _decode_ is True, the bytes object is decoded into a str object. If a timeout is specified and not None, the method will block for at most _timeout_ seconds, then raise a `socket.timeout` exception.

* QueuedSocket.close(timeout=1)
  Shuts down the connection and closes the underlying `agutil.io.Socket`.  If a timeout is specified, this is the maximum amount of time the QueuedSocket will wait for its background thread to finish before closing the socket.

* QueuedSocket.settimeout(timeout)
  Sets the socket timeout.  This method is identical to `agutil.io.Socket.settimeout()`

* QueuedSocket.gettimeout()
  Returns the current timeout.  This method is identical to `agutil.io.Socket.gettimeout()`

* queuedsocket.flush()

  Waits for all queued outgoing messages to be sent, then returns.

---

##### Note on padding:

QueuedSockets add a few extra bytes to each message sent to indicate the channel of the message.  In addition to the padding added by the underlying agutil.io.Socket protocol (see [this note](https://github.com/agraubert/agutil/wiki/io.Socket#note-on-padding) for a description of Socket message padding), QueuedSockets add a minimum of 5 bytes to each message.  The formula for the exact amount of padding added for a channel name with a length _len_ is as follows: `padding = 5 + len`