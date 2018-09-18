## agutil.ActiveTimeout
This class has been added to manage a timeout over a set of operations. Specifically,
to enforce that several blocking operations all complete within the given timeout.
The enforcement is not automatic, but relies on checking the timeout when possible

##### API
* ActiveTimeout(_t_): _(Constructor)_

  Constructs a new `agutil.ActiveTimeout` with the specified timeout.
  _t_ should be a positive number indicating an amount of seconds, or `None` if the timeout should not expire.
  This class may be used as a context manager.
  **Note:** This class will not automatically raise timeout exceptions; call `ActiveTimeout.update()` to check if the timeout has expired

* ActiveTimeout.\_\_enter\_\_(): _(Context manager entry)_

  Resets the timer and starts recording time

* ActiveTimeout.\_\_exit\_\_(): _(Context manager exit)_

  Updates the remaining time, but will not raise a timeout exception if the timeout has elapsed.

* ActiveTimeout.update():

  Updates the time remaining. If the timeout has expired, it raises `agutil.TimeoutExceeded`.

* ActiveTimeout.thread_timeout: _(Property, Readonly)_

  This property always reflects the time remaining in a format useable by the `threading` module.
  It returns the current time remaining, or -1 if the _t_ was None.
  This property may be passed as the timeout to native locks so that
  they will timeout when the ActiveTimeout expires.
  **Note:** This property calls `ActiveTimeout.update()` and will raise `agutil.TimeoutExceeded` if the timout has expired

* ActiveTimeout.socket_timeout: _(Property, Readonly)_

  This property always reflects the time remaining in a format useable by the `socket` module.
  It returns the current time remaining (including if _t_ was None).
  This property may be passed as the timeout to native sockets or any sockets in the `agutil.io` and `agutil.security` modules so that network operations will timeout when the ActiveTimeout expires.
  **Note:** This property calls `ActiveTimeout.update()` and will raise `agutil.TimeoutExceeded` if the timout has expired