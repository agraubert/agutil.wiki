## security.SECURESOCKET
The `agutil.security` module includes the `SecureSocket` class, which wraps over an `agutil.io.Socket` instance.
A `SecureSocket` class allows for encrypted communications using RSA or AES encryption.  This class extends [agutil.io.MPlexSocket](https://github.com/agraubert/agutil/wiki/io.MPlexSocket), so in addition to the methods listed below, it supports all methods of the MPlexSocket class.

The previous `agutil.security.SecureSocket` class has been completely overhauled to provide lower-level functionality.  For a class similar to the old `SecureSocket` see: `SecureConnection`.

##### API
* SecureSocket(_address_, _port_, _password_=`None`, _rsabits_=`4096`, _timeout_=`3`, _logmethod_=`agutil.DummyLog`) _(Constructor)_

  _address_ and _port_ are used to establish a connection to a remote socket.
  If _password_ is set and not None, it is used to generate a new AES ECB cipher
  which provides the lowest level of encryption for the socket (used for basic
  communications between the sockets). Both sockets must use the same _password_.
  _rsabits_ sets the size of the RSA keypair used for exchanging RSA messages with
  the remote socket.  _timeout_ sets the default timeout for receiving incoming
  messages (must be None, or a non-negative integer). _logmethod_ specifies a
  logging object to use (it defaults to `agutil.DummyLog`), but may also be an
  `agutil.Logger` instance or a bound method returned by `agutil.Logger.bindToSender()`.

* SecureSocket.send(_msg_, _channel_=`'\_\_rsa\_\_'`, _sign_=`'SHA-256'`)
* SecureScoket.sendRSA(_msg_, _channel_=`'\_\_rsa\_\_'`, _sign_=`'SHA-256'`)
  Encrypts _msg_ using the remote socket's public key and sends over the channel _channel_.
  If _msg_ is longer than the remote public key can encrypt, it is broken into
  chunks and each chunk is encrypted before transmission. _sign_ can be `False`,
  or one of `'MD5'`, `'SHA-1'`, `'SHA-224'`, `'SHA-256'`, `'SHA-384'`, or `'SHA-512'`.
  If _sign_ is not `False`, the rsa signature of _msg_ is computed using the specified
  hashing algorithm and sent to the remote socket.

* SecureSocket.recv(_channel_=`'\_\_rsa\_\_'`, _decode_=`False`, _timeout_=`-1`)
* SecureSocket.recvRSA(_channel_=`'\_\_rsa\_\_'`, _decode_=`False`, _timeout_=`-1`)
  Waits to receive a message on the _channel_ channel, then decrypts using this socket's private key.
  If _decode_ is true, the decrypted bytes object is decoded into a str object.
  _timeout_ sets the maximum time allowed for any single operation with the remote
  socket (thus the `.recvRSA` method may take longer to complete as a whole).
  If _timeout_ is -1, it defaults to the `SecureSocket`'s default timeout parameter.
  If the remote socket elects to send a message signature (the default), the message will be
  verified against the signature. This will raise `rsa.pkcs1.VerificationError`
  if signature verification fails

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