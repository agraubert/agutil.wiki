## agutil utility methods
The following utility methods are available directly from the `agutil` module.

* agutil.intToBytes(num, padding\_length=0):

  Converts the int _num_ to its big-endian byte representation.  If the length of the converted bytestring is less than _padding\_length_, 0-bytes (`\x00`) are added to the beginning of the string.  This has to do with an inherent issue with int<->byte conversion: 0-bytes in more-significant end of a bytestring are equivalent to adding zeroes to the left of an integer.  These bytes are lost in a conversion from bytes->int.  _padding\_length_ provides a solution if the length of the original bytestring is known.  For conversions of int->bytes->int, the _padding\_length_ parameter is not needed.  For conversions of bytes->int->bytes, it may be necessary to either communicate the desired length in advance, or prepend a non-zero byte to the start of the string

* agutil.bytesToInt(num):

  Converts the byte sequence _num_ into an integer

* agutil.byte_xor(b1, b2):

  Returns a byte sequence equivalent to the XOR of each byte in _b1_ with the corresponding byte in _b2_

* agutil.split_iterable(seq, length):

  Yields iterables which take from _seq_ in chunks up to _length_.  Each iterable returned will yield up to _length_ items.  If chained together, the iterables returned would iterate the same sequence as _seq_.

* agutil.hashfile(_filepath_, _algorithm_='sha1', _length_=None):

  Opens the file at the requested _filepath_ and generates a hash using the specified
  _algorithm_.  If _filepath_ cannot be found, it raises a `FileNotFoundError`.
  If _algorithm_ is not available on the current platform, it raises a `ValueError`.
  If _length_ is provided and is not None, it is passed to `algorithm.digest()`
  for variable length digest algorithms (**shake_128** and **shake_256**)

* agutil.byteSize(_n_):

  Returns a string with _n_ converted to the highest unit of Bytes where _n_ would
  be at least 1 (caps at ZiB), rounded to 1 decimal place.  Examples:

  * byteSize(1) = `1B`
  * byteSize(1023) = `1023B`
  * byteSize(1024) = `1KiB`
  * byteSize(856633344) = `816.9MiB`
  * byteSize(12379856472314232739172) = `10.5ZiB`

* agutil.cmd(_expr_, _display_=True):

  Executes _expr_ in a background shell and returns a `agutil.ShellReturnObject` afterwards.
  _expr_ can either be a single command string, or a list/tuple of command arguments
  (which will be quoted and escaped if necessary).
  If _display_ is True, the stdout and stderr from the background shell will be
  displayed live in the interpreter in addition to being captured in the
  returned `agutil.ShellReturnObject`

* agutil.first(_iterable_, _predicate_):

  Takes an _iterable_ and returns the first item for which _predicate_(item) is True.
  If _predicate_ is callable, it must be a function which takes a single argument
  (if the result of the function is 'Truthly' the item in the iterable will be returned).
  Alternatively, _predicate_ may be an object, in which case `first()` will return
  the first item in the _iterable_ which compares equal to the given _predicate_
  object