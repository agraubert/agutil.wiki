## bio.MAF2BED
The `agutil.bio` module provides a command line interface for converting maf files into bed files.
To follow the bed format, and to reduce the size of the bed itself, maf2bed generates two files by default.
A `.bed` file with entries in the format of: `Chromosome Start Stop Key`
and a `.key` file with entries in the format of: `Key <All fields present in the original maf>`

###### COMMAND USAGE
* `$ maf2bed convert <input> <output> [--exclude-silent] [--skip-keyfile]`

  Converts the file _input_ to _output_ and _output_.key files.
  If _--exclude-silent_ is set, silent mutations are not included in the output.
  If _--skip-keyfile_ is set, the program only generates a single file, _output_ which is identical to the _input_ file, except that start and stop coordinates have been shifted to 0-based

* `$ maf2bed lookup <input> <keys...>`

  Looks up the entries for each key listed in _keys_ in the keyfile _input_

* `$ maf2bed --version`

  Display the current version and exit