## security.SECURESERVER
The `agutil.security` module includes the `SecureServer` class, which is similar to the `agutil.io.SocketServer` class, but it returns `SecureConnection` instances instead of `Socket` instances.

##### API
* SecureServer(port, address='', queue=3, password=None, rsabits=4096, childtimeout=3, childlogger=DummyLog) _(constructor)_
  Binds to _port_ and accepts new connections. _port_, _address_, and _queue_ work identically to `agutil.io.SocketServer` (as the `SecureServer` uses a `SocketServer` internally).  _password_, _rsabits_, _childtimeout_, and _childlogger_  set the _password_, _rsabits_, _timeout_, and _logmethod_ arguments (respectively) to the `SecureConnection` constructor for each accepted connection.
  _childlogger_ defaults to `agutil.DummyLog` (which does not log anything).  _childlogger_ may either be an `agutil.Logger` class, or a bound method returned by `agutil.Logger.bindToSender()`.

* SecureServer.accept()
  Waits for a connection and returns a new `SecureConnection`

* SecureServer.close()
  Closes the underlying `SocketServer`