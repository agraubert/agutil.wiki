## security.SecureConnection
The `agutil.security` module includes the `SecureConnection` class which provides a high-level interface for sending and receiving secure messages and files.

##### API
* SecureConnection(address, port, password=None, rsabits=4096, timeout=3, logmethod=DummyLog) _(constructor)_

  Opens a new secure connection to the address specified by opening a new `SecureSocket` to use internally.
  If _address_ is set to '' or 'listen', the `SecureConnection` will listen for an incoming connection on _port_.
  Otherwise, it attempts to connect to another `SecureConnection` on the specified _port_ at _address_.
  _password_ and _rsabits_ configure the internal `SecureSocket`, and are used for its constructor.
  _timeout_ sets the default timeout on the internal `SecureSocket`.
  _logmethod_ specifies a logging object to use.  It defaults to `agutil.DummyLog` (which does not log anything).  _logmethod_ may either be an `agutil.Logger` class, or a bound method returned by `agutil.Logger.bindToSender()`.

* SecureConnection.send(_msg_):

  Sends _msg_ to the remote socket using RSA encryption. The RSA signature of _msg_ is also sent.
  Returns a the task name used to send the _msg_. Use `confirm()` to
  check if the task was a success

* SecureConnection.confirm(_task_, _timeout_=`-1`):

  Waits for confirmation of the _task_ from the remote socket.
  If _timeout_ is a positive number, it waits at most _timeout_ seconds.
  If _timeout_ is `None`, it blocks indefinitely. If _timeout_ is `-1`, it uses the default timeout specified in the constructor.
  Returns `True` or `False` indicating success or failure of the task on the remote end. Raises a `socket.Timeout` exception if the _timeout_ expires.
  Confirmations are sent automatically by the remote socket, but must be `confirm()`-ed manually.
  If a _task_ fails or times out, it is the programmers responsibility to re-attempt the task, if desired.

* SecureConnection.read(_decode_=`True`, _timeout_=`-1`):

  Waits for a message from the remote socket.
  If _timeout_ is a positive number, it waits at most _timeout_ seconds.
  If _timeout_ is `None`, it blocks indefinitely. If _timeout_ is `-1`, it uses the default timeout specified in the constructor.
  Returns `True` or `False` indicating success or failure of the task on the remote end. Raises a `socket.Timeout` exception if the _timeout_ expires.
  If _decode_ is `True`, the message will be decoded to a string when returned

* SecureConnection.sendfile(_filename_):

  Prepares the file specified by _filename_ to be sent and informs the remote socket that the file is available for transfer.
  Starts a background thread which waits for a response from the remote socket before encrypting and sending the file using AES CBC encryption.
  Returns a the task name used to send the file. Use `confirm()` to
  check if the task was a success.

* SecureConnection.savefile(_destination_=`None`, _timeout_=`-1`, _force_=`False`):

  Processes the oldest pending file transfer request or waits at most _timeout_ seconds to receive one.
  If _timeout_ is a positive number, it waits at most _timeout_ seconds.
  If _timeout_ is `None`, it blocks indefinitely. If _timeout_ is `-1`, it uses the default timeout specified in the constructor.
  Returns `True` or `False` indicating success or failure of the task on the remote end. Raises a `socket.Timeout` exception if the _timeout_ expires.
  If _force_ is not `True`, this method will request user confirmation before completing the transfer.
  Once the transfer begins, the socket must receive at least one chunk every _timeout_ seconds or it will raise a `socket.Timeout` exception.
  _destination_ should be the path where the file will be saved.
  If _destination_ is `None`, the file will be saved in the current directory, using the original filename.

* SecureConnection.shutdown(timeout=-1)
* SecureConnection.close(timeout=-1)

  Closes the underlying socket

* SecureConnection.flush()

  Waits for all files to finish sending