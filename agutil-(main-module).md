## agutil utility methods
The following utility methods are available directly from the `agutil` module.

* agutil.intToBytes(num, padding\_length=0):

  Converts the int _num_ to its big-endian byte representation.  If the length of the converted bytestring is less than _padding\_length_, 0-bytes (`\x00`) are added to the beginning of the string.  This has to do with an inherent issue with int<->byte conversion: 0-bytes in more-significant end of a bytestring are equivalent to adding zeroes to the left of an integer.  These bytes are lost in a conversion from bytes->int.  _padding\_length_ provides a solution if the length of the original bytestring is known.  For conversions of int->bytes->int, the _padding\_length_ parameter is not needed.  For conversions of bytes->int->bytes, it may be necessary to either communicate the desired length in advance, or prepend a non-zero byte to the start of the string

* agutil.bytesToInt(num):

  Converts the byte sequence _num_ into an integer

* agutil.byte_xor(b1, b2):

  Returns a byte sequence equivalent to the XOR of each byte in _b1_ with the corresponding byte in _b2_

* agutil.clump(_seq_, _length_):
* agutil.split_iterable(_seq_, _length_):

  Yields iterables which take from _seq_ in chunks up to _length_.  Each iterable returned will yield up to _length_ items.  If chained together, the iterables returned would iterate the same sequence as _seq_. **Note:** You
  should not use the returned iterables out of order. Each iterable will always
  yield the correct number of elements, but elements will be out of order if you
  do not completely exhaust one iterable before moving to the next

* agutil.splice(_seq_):

  Takes an iterable, _seq_, which yields **N** items, each of length **M** and returns
  a list of **M** generators which each yield **N** items. This is essentially the
  opposite of the builtin `zip`. The width of _seq_ is determined by its first element,
  and `splice` will provide a number of iterators equal to that width.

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

* agutil.context_lock(_lock_, _timeout_=`-1`): _(Context Manager)_

  Returns a context manager object. When entering the context it attempts to
  acquire the _lock_. If _timeout_ is a non-negative number, it waits at most
  _timeout_ seconds before raising `agutil.LockTimeoutExceeded`. When exiting
  the context, it always attempts to release the _lock_, regardless of any
  exceptions which may have occurred within the context.

* agutil.TimeoutExceeded: _(Exception)_

  `OSError` -> `socket.timeout` -> `agutil.TimeoutExceeded`
  This exception is raised by `agutil.ActiveTimeout` when the timeout has expired

* agutil.LockTimeoutExceeded: _(Exception)_

  `OSError` -> `socket.timeout` -> `agutil.TimeoutExceeded` -> `agutil.LockTimeoutExceeded`
  This exception is raised by `agutil.context_lock` when it fails to acquire the
  lock within the provided timeout

## Argparse File Types:

The following classes can be passed to `argparse.ArgumentParser.add_argument` as the `type` parameter. They can be used to accept Files, Files of File Names, and Directories, and then convert the string argument into a variety of types to handle different requirements

### agutil.FileType

* FileType(\*_extensions_, _compression_=`False`, _output_=`None`, _existence_=`os.path.isfile`, \*\*_kwargs_) _(Constructor)_

  Initializes a new `FileType` object. When called on a string, the `FileType` instance
  will check that the string is a valid filepath ending in one of the provided _extensions_.
  If _extensions_ is empty, any valid filepath will be accepted regardless of extension.
  If _compression_ is `True`,
  it will also accept filepaths which end in one of the provided _extensions_ followed
  by ".gz", ".bgz", or ".bz2". If _compression_ is a list, it is taken to be the
  set of allowed compression extensions. _output_ and arbitrary keyword arguments
  control the type of output from calling the `FileType` instance. For descriptions
  of those arguments, see `FileType.__call__`. _existence_ should be a callable,
  which is used to determine if a given argument exists. It defaults to `os.path.isfile`

* FileType.\_\_call\_\_(_arg_) _(Call operator)_

  Checks that the provided _arg_ is a valid filepath and ends in one of the allowed
  _extensions_ (as specified in the constructor). If both of those are true, return
  the absolute filepath for _arg_. Otherwise raise an `argparse.ArgumentTypeError`.
  If _output_ was set to a _String_ in the constructor, this method will return
  a _File-Like object_ instead of an absolute filepath. The value of _output_ is
  used as the _mode_ argument to `open`. Additionally, the value of _kwargs_ in
  the constructor will be unpacked as keyword arguments to `open`.
  If _output_ was a _String_, _arg_ ends in ".gz", ".bgz", or ".bz2", and that
  compression extension existed in the _compression_ argument to the constructor,
  the appropriate compression library will be used to open the file, so that the
  returned _File-Like object_ reads decompressed data. The constructor's _output_
  and _kwargs_ arguments will also be used when opening a compressed file.

### agutil.DirType

* DirType(_existence_=`os.path.isdir`) _(Constructor)_

  Initializes a new `DirType` object.
  _existence_ should be a callable, which is used to determine if a given argument
  exists. It defaults to `os.path.isdir`

* DirType.\_\_call\_\_(_arg_) _(Call operator)_

  Checks that the provided _arg_ is a valid path to a directory and returns the
  absolute filepath. Otherwise it raises an `argparse.ArgumentTypeError`.

### agutil.FOFNType

* FOFNType(\*_extensions_, _min\_paths_=`1`, _as\_list_=`False`, _as\_handle_=`False`, _allow\_direct_=`False`, _existence_=`os.path.isfile`, \*\*_kwargs_) _(Constructor)_

  Initializes a new `FOFNType` instance. _extensions_ should be a list of `str`,
  `FileType`, `DirType`, or `FOFNType` instances, together representing the set
  of acceptable files in the FOFN. Remaining arguments are stored and affect the
  behavior of `FOFNTYPE.__call__`. _existence_ should be a callable, which is used
  to determine if a given argument exists. It defaults to `os.path.isfile`

* FOFNType.\_\_call\_\_(_arg_) _(Call operator)_

  Checks that the provided _arg_ is a valid filepath. Returns the absolute filepath
  of _arg_.
  If _min\_paths_ was greater than `0` in the constructor, the file will be opened
  and the first _min\_paths_ lines will be checked against the _extensions_ provided
  in the constructor. If there are less than _min\_paths_ lines or any of the checked
  lines is rejected by all _extensions_, raise an `argparse.ArgumentTypeError`.
  If _as\_list_ is `True`, all lines will be checked and this method will return
  a list of the absolute filepaths contained in the FOFN instead of the absolute
  filepath of _arg_. If _as\_handle_ is `True`, this method will return an open
  _File-Like object_ to _arg_ instead of the absolute filepath. The value of _kwargs_
  in the constructor is unpacked when calling `open`. If both _as\_list_ and _as\_handle_
  were true, this method will return a list of _File-Like objects_ each open to
  one of the files listed in the FOFN. When checking the lines of the FOFN, if
  any of the checks fail (raising an `argparse.ArgumentTypeError`) and _allow\_direct_
  was `True` in the constructor, attempt to check _arg_ directly against the set
  of _extensions_ (instead of treating it like a file containing files to check).
  If _arg_ matches one of the _extensions_, this method continues as if it was parsing
  a FOFN containing _arg_ on one line. In other words, it returns the same result
  that it would return if this method had been called on a filepath to a file
  containing _arg_ and nothing else. Depending on the return type, a temporary
  file may be created, in which case, it will automatically be deleted when the
  interpreter exits