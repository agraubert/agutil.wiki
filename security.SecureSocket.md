## security.SECURESOCKET
The `agutil.security` module includes the `SecureSocket` class, which wraps over an `agutil.io.Socket` instance.
A `SecureSocket` class allows for encrypted communications using RSA or AES encryption.  This class extends [agutil.io.QueuedSocket](https://github.com/agraubert/agutil/wiki/io.QueuedSocket), so in addition to the methods listed below, it supports all methods of the QueuedSocket class.

The previous `agutil.security.SecureSocket` class has been completely overhauled to provide lower-level functionality.  For a class similar to the old `SecureSocket` see: `SecureConnection`.

##### API
* SecureSocket(socket, password=None, rsabits=4096, timeout=3, logmethod=DummyLog) _(constructor)_
  Initializes an `agutil.security.SecureSocket` object around an `agutil.io.Socket` instance.
  Generates a new RSA keypair of _rsabits_ size, and exchanges public keys with the remote socket (which must also be a `SecureSocket`).
  If _password_ is set, and not None, it is used to generate an AES ECB cipher which is used to encrypt all basic communications between the sockets (the remote socket must use the same password).
  _timeout_ sets the default timeout for receiving incoming messages (must be None or a non-negative integer).
  _logmethod_ specifies a logging object to use.  It defaults to `agutil.DummyLog` (which does not log anything).  _logmethod_ may either be an `agutil.Logger` class, or a bound method returned by `agutil.Logger.bindToSender()`.

* SecureSocket.send(msg, channel='\_\_rsa\_\_')
* SecureScoket.sendRSA(msg, channel='\_\_rsa\_\_')
  Encrypts _msg_ using the remote socket's public key and sends over the channel _channel_.  If _msg_ is longer than the remote public key can encrypt, it is broken into chunks and each chunk is encrypted before transmission.

* SecureSocket.recv(channel='\_\_rsa\_\_', decode=False, timeout=-1)
* SecureSocket.recvRSA(channel='\_\_rsa\_\_', decode=False, timeout=-1)
  Waits to receive a message on the _channel_ channel, then decrypts using this socket's private key.  If _decode_ is true, the decrypted bytes object is decoded into a str object.  _timeout_ sets the maximum time allowed for any single operation with the remote socket (thus the `.recvRSA` method may take longer to complete as a whole).  If _timeout_ is -1, it defaults to the `SecureSocket`'s default timeout parameter

* SecureSocket.sendAES(msg, channel='\_\_aes\_\_', key=False, iv=False)
  Encrypts _msg_ using an AES cipher and sends to the remote socket over the channel _channel_.  If _msg_ is a `BytesIO` object, bytes will be read from the file and transmitted, instead of transmitting _msg_ itself.  If both _key_ and _iv_ are False, the cipher used for encryption is the same as the `SecureSocket`'s base cipher (an ECB cipher if _password_ was set in the constructor, or no cipher at all otherwise).  If _key_ is True or a bytes object, the cipher used for encryption is an AES ECB cipher using _key_ as the key (if _key_ is true, a random 32-byte key is generated).  If both _key_ and _iv_ are True or bytes objects, the cipher used for encryption is an AES CBC cipher using _key_ as the key and _iv_ as the initialization vector (if _key_ is true, a random 32-byte key is generated; if _iv_ is true, a random 16-byte vector is generated).  If an AES cipher is used that isn't the socket's base cipher, the _key_ is transmitted using the `.sendRSA` method

* SecureScoket.recvAES(channel='\_\_aes\_\_', decode=False, timeout=-1, output_file=None)
  Waits to receive a message on _channel_ then decrypts using an AES cipher.  The type of cipher used is determined by the sending socket.  _timeout_ behaves identical to how it does in `.recvRSA`.  If output_file is a BytesIO object, the decrypted data is written to that file.  If it is a str object, that is used as a filename to output the decrypted data.  Otherwise, the decrypted data is returned.  If _decode_ is True and _output\_file_ is None, then the decrypted bytes object is encoded to a str object before returning

* SecureSocket.sendRAW msg, channel='\_\_raw\_\_')
  Sends _msg_ over the channel _channel_ with no encryption

* SecureSocket.recvRAW(channel='\_\_raw\_\_', decode=False, timeout=-1)
  Waits to receive a message on _channel_ then returns.  Waits at most _timeout_ seconds (or the default timeout of the `SecureSocket` if timeout is -1).  If _decode_ is True, then the received bytes object is decoded into a str object before returning

* SecureSocket.settimeout(timeout)
  Sets the default timeout to _timeout_

* SecureSocket.gettimeout()
  Returns the current default timeout

* SecureSocket.close()
  Closes the underlying `Socket` and terminates the connection