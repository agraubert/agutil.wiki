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