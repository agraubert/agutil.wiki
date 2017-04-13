## security.ENCRYPTFILE security.DECRYPTFILE
The `agutil.security` module includes two methods at the module level for file encryption and decryption: `encryptFile()` and `decryptFile()`.

##### API
* encryptFile(input\_filename, output\_filename, cipher, validate=False):

  Encrypts the file specified by _input\_filename_ and saves it to _output\_filename_ using _cipher_.
  The cipher is not required to be any class, but it must support an `encrypt()` method, which takes a chunk of text, and returns a ciphered chunk.  Padding is handled internally (chunks are padded to 16-byte intervals).
  If _validate_ is `True`, encrypt and prepend 16 known bytes to the beginning of the output file.

* decryptFile(input_filename, output\_filename, cipher, validate=False):

  Decrypts the file specified by _input\_filename_ and saves it to _output\_filename_ using _cipher_.
  The cipher is not required to be any class, but it must support an `decrypt()` method, which takes a chunk of ciphertext, and returns a deciphered chunk.  Unpadding is handled internally (chunks are padded to 16-byte intervals).
  If _validate_ is `True`, decrypt the first 16 bytes of the file and check against the expected value.
  If the bytes match the expectation, discard them and continue decryption as normal.  If the bytes do not match, raise a `KeyError`