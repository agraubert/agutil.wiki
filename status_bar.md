## status_bar
The `agutil` module includes the class, `status_bar`.
A `status_bar` instance provides a status indicator which can be updated at any time.
The display is only updated when necessary, so there is minimal drawback for updating the instance frequently

###### API
* status_bar(_maximum_, _show\_percent_=`True`, _init_=`True`, _prepend_=`""`, _append_=`""`, _cols_=`int(get\_terminal\_size()[0]/2)`, _update\_threshold_=`.00005`, _debugging_=`False`, _file_=`None`): _(Constructor)_

  Creates a new status_bar instance ranging from 0 to _maximum_.
  _show\_percent_ toggles whether or not a percentage meter should be displayed to the right of the bar.
  _init_ sets whether or not the status_bar should immediately display.  If set to false, the bar is displayed at the first update.
  _prepend_ is text to be prepended to the left of the bar.  It will always remain to the left of the bar as the display updates.  **WARNING** Prepended text offsets the bar.  If any part of the bar (including prepended or appended text) extends beyond a single line on the console, the status bar will not display properly.  Prepended text should be kept short.
  _append_ is text to be appended to the right of the bar.  It will always remain to the right of the bar as the display updates.  **WARNING** Appended text extends the display.  If any part of the bar (including prepended or appended text) extends beyond a single line of the console, the status bar will not display properly.  Appended text should be kept short.
  _cols_ sets how long the bar should be.  It defaults to half the terminal size.
  _update\_threshold_ sets the minimum change in percentage to trigger an update to the percentage meter.
  _debugging_ triggers the status_bar to never print to stdout.  If set true, no output will be produced, but exact string of what *would* be displayed is maintained at all times in the _display_ attribute.
  _file_ sets the file object where the status bar will be displayed. If _file_ is `None` (default), the status_bar will use sys.stdout

* status_bar.iter(_iterable_, _maximum_=None, _iter\_debug_=False, \*\*_kwargs_): _(Classmethod, Generator)_

  Takes an _iterable_ and yields elements from it while updating a status bar automatically.
  The _maximum_ argument is used to set the maximum of the created status bar.
  If _maximum_ is omitted or None, `len()` will be called on the iterable to determine
  its size. If _iter\_debug_ is True, this method will first yield the status bar
  before iterating over elements of the provided iterable (for debugging purposes).
  _kwargs_ are passed to the `status_bar` constructor.

* status_bar.update(value=None):

  updates the display iff _value_ would require a change in the length of the progress bar, or if it changes the percentage readout by at least _update\_threshold_. If _value_ is None, the bar's current value will be incremented by one.

* status_bar.clear(erase=True):

  Clears the readout from stdout.
  If _erase_ is true, the readout is cleared entirely.
  Otherwise, the cursor position is simply reset to the front of the bar, which will overwrite characters in the readout with subsequent output to stdout by any source

* status_bar.prepend(text, updateText=True):

  Displays _text_ to the left of the bar. It will always remain to the left of the bar as the display updates.  **WARNING** Prepended text offsets the bar.  If any part of the bar (including prepended or appended text) extends beyond a single line on the console, the status bar will not display properly.  Prepended text should be kept short. If _updateText_ is True, the display is immediately re-drawn to reflect the new text.  Otherwise, the display will wait until the next time update() is called before updating the text

* status_bar.append(text, updateText=True):

  Displays _text_ to the right of the bar.  It will always remain to the right of the bar as the display updates.  **WARNING** Appended text extends the display.  If any part of the bar (including prepended or appended text) extends beyond a single line of the console, the status bar will not display properly.  Appended text should be kept short. If _updateText_ is True, the display is immediately re-drawn to reflect the new text.  Otherwise, the display will wait until the next time update() is called before updating the text

* status_bar.\_\_enter\_\_(): _(Context manager entry)_

  Immediately initializes the display and returns the status_bar object

* status_bar.\_\_exit\_\_(self, type, value, traceback): _(Context manager exit)_

  Clears and erases the display

* status_bar.passthrough(_value_):

  Returns _value_ unchaged, but increments the `status_bar` by 1. Useful for updating
  a bar in list certain comprehensions where `status_bar.iter` is infeasible.