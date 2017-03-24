## security.AGUTIL-SECURE
The `agutil.security` module provides a command line interface for encrypting and decrypting files.

##### COMMAND USAGE
* `$ agutil-secure {encrypt, decrypt} input output password [--py33] [-h]`
  Reads from _input_ and either encrypts or decrypts data before writing to _output_.  Note that files encrypted on python 3.3, or using the _--py33_ flag, can only be decrypted on 3.3 (or with the flag) and visa-versa.

  positional arguments:

  * _{encrypt,decrypt}_  Sets the mode to either encryption or decryption

  * _input_              Input file to encrypt or decrypt

  * _output_             Where to save the encrypted or decrypted file

  * _password_           The password to encrypt or decrypt with. Note: passwords containing (spaces) must be encapsulated with quotations ("")

  optional arguments:

   * _-h, --help_         show this help message and exit

   * _--py33_             Forces encryption or decryption to use the simplified, 3.3 compatable pbkdf2_hmac