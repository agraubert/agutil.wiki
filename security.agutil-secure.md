## security.AGUTIL-SECURE
The `agutil.security` module provides a command line interface for encrypting and decrypting files.

##### COMMAND USAGE
* `agutil-secure [-h] [-p PASSWORD] [-o OUTPUT] [--py33] [-f] [-v] {encrypt,decrypt}
input [input...]`

  positional arguments:
    * _{encrypt,decrypt}_:     Sets the mode to either encryption or decryption
    * _input_:                 Input file(s) to encrypt or decrypt

  optional arguments:
    * _-h, --help_:            show this help message and exit
    * _--version_:        Display the current version and exit
    * _-p PASSWORD, --password PASSWORD_:
                          The password to encrypt or decrypt with. Note:
                          passwords containing (spaces) must be encapsulated
                          with quotations ("")
    * _-o OUTPUT, --output OUTPUT_:
                          Where to save the encrypted or decrypted file(s). If
                          omitted, agutil-secure will replace the input file(s).
                          If any output files are provided, you must provide the
                          same number of outputs as inputs, by providing the -o
                          argument multiple times
    * _--py33_:                Forces encryption or decryption to use the simplified,
                          3.3 compatable pbkdf2_hmac
    * _-f, --force_:           Attempts to decrypt the file without verifying the
                          password. Files encrypted with agutil version 1.1.3
                          and earlier MUST be decrypted with this option
    * _-v, --verbose_:         Display the progress of the operation