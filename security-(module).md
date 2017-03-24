## security.ENCRYPTFILE security.DECRYPTFILE
The `agutil.security` module includes two methods at the module level for file encryption and decryption: `encryptFile()` and `decryptFile()`.

##### API
* encryptFile(input\_filename, output\_filename, cipher)
  Encrypts the file specified by _input\_filename_ and saves it to _output\_filename_ using _cipher_.
  The cipher is not required to be any class, but it must support an `encrypt()` method, which takes a chunk of text, and returns a ciphered chunk.  Padding is handled internally (chunks are padded to 16-byte intervals).

* decryptFile(input_filename, output_filename, cipher)
  Decrypts the file specified by _input\_filename_ and saves it to _output\_filename_ using _cipher_.
  The cipher is not required to be any class, but it must support an `decrypt()` method, which takes a chunk of ciphertext, and returns a deciphered chunk.  Unpadding is handled internally (chunks are padded to 16-byte intervals).