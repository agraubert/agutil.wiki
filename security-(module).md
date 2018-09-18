## agutil.security (module)
The `agutil.security` module includes two methods at the module level for file encryption and decryption: `encryptFile()` and `decryptFile()`. Additionally, several exceptions are defined for use by the ciphers

##### API
* encryptFile(_input\_filename_, _output\_filename_, _key_, _nonce_=`None`, \*\*_kwargs_):

  Opens _input\_filename_ and _output\_filename_ and passes their file handles,
  along with the other arguments, to `encryptFileObj()`. For a description of that
  function, see below.

* encryptFileObj(_reader_, _writer_, _key_, _nonce_=`None`, \*\*_kwargs_):

  Encrypts the data read from _reader_ using the cipher and writes it to _writer_.
  Initializes an `agutil.security.EncryptionCipher` to handle the encryption.
  _kwargs_ are passed to the constructor of the `EncryptionCipher` and may be
  any valid keyword argument to `configure_cipher()` (see [ciphers](https://github.com/agraubert/agutil/wiki/security-Ciphers)).
  Padding is handled internally (chunks are padded to 16-byte intervals).

* decryptFile(_input\_filename_, _output\_filename_, _key_, _nonce_=`None`, _compatability_=`False`):

  Opens _input\_filename_ and _output\_filename_ and passes their file handles,
  along with the other arguments, to `decryptFileObj()`. For a description of that
  function, see below.

* decryptFileObj(_reader_, _writer_, _key_, _nonce_=`None`, _compatability_=`False`):

  Decrypts the data read from _reader_ using _cipher_ and writes it to _writer_.
  Initializes an `agutil.security.DecryptionCipher` to handle decryption.
  The cipher can handle data encrypted by `agutil` versions 1.2.0 and newer.
  _compatability_ must be `True` to decrypt data from earlier versions.

* CipherError: _(Exception)_

  `ValueError` -> `CipherError`
  This is the parent exception type for other cipher errors

* EncryptionError: _(Exception)_

  `ValueError` -> `CipherError` -> `EncryptionError`
  Raised by `agutil.security.EncryptionCipher` if there is an error during encryption

* DecryptionError: _(Exception)_

  `ValueError` -> `CipherError` -> `DecryptionError`
  Raised by `agutil.security.DecryptionCipher` if there is an error during decryption

* HeaderError: _(Exception)_

  `ValueError` -> `CipherError` -> `HeaderError`
  Raised by ciphers if the header is in an invalid state

* HeaderLengthError: _(Exception)_

  `ValueError` -> `CipherError` -> `HeaderError` -> `HeaderLengthError`
  Raised by `agutil.security.DecryptionCipher` if there was not enough initial data to initialize the cipher

* InvalidHeaderError: _(Exception)_

  `ValueError` -> `CipherError` -> `HeaderError` -> `InvalidHeaderError`
  Raised by ciphers if the header is corrupt or does not specify a valid configuration