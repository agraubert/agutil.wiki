## LOGGER
The `agutil` module includes the `Logger` class, which provides a simple interface for quick logging.  Messages can be logged over specific channels, and each channel can be set to log to a file, stdout, neither, or both.  The actual `Logger` instance is meant to be the point of control for the log.  All `agutil` classes which support logging will log messages through the lambda returned by `Logger.bindToSender()`.

Note: `agutil` also includes `DummyLog`, a default log used in other `agutil` classes which does no actual logging or printing

##### API
* Logger(filename, header="Agutil Logger", log_level=LOGLEVEL_INFO, stdout_level=LOGLEVEL_NONE) _(constructor)_
  Constructs a new `Logger` instance.  If _filename_ is not None, it is taken to be the filename the logger should use for its file log.
  _header_ is a simple description of what is being logged, and is printed to the top of the log.  _log\_level_ sets the minimum allowed channel for messages being logged (see: [Default Channels](#default-channels)).  _stdout\_level_ sets the minimum allowed channel for message to be printed to stdout as they're logged (see: [Default Channels](#default-channels)).

* Logger.log(message, sender="ANONYMOUS", channel="INFO")
  Queues the message _message_ to be logged.  _sender_ and _channel_ convey additional information regarding what is logging the message and why, and are also used to determine if and where the message is logged.

* Logger.close()
  Immediately stops accepting new messages to log, and waits up to 1 second for the logger background thread to finish processing its backlog of messages and perform other shutdown tasks

* Logger.bindToSender(sender, can_close=True)
  Binds _sender_ to the _sender_ argument of `Logger.log()` and returns the bound function, with some additional connections to the `Logger` (such as the ability to generate new bound methods for subordinates, or to close the log).
  _can\_close_ controls whether or not the returned lambda has the capacity to close the log.  By default, `Logger.bindToSender()` returns bound methods which can close the log, but subordinate bound methods returned by the original cannot.  The intent is that many different classes (some embedded or extended) can share the same `Logger` object, but only the top level objects will actually close the log.  In addition to calling the returned method, the function returned by `bindToSender()` also has a `.name` attribute (which is set to the _sender_ argument), a `.close()` method (which will close the `Logger` it's attached to iff _can\_close_ was True), and a `.bindToSender()` method (identical to this one, except that _can\_close_ will always be False and cannot be overridden).

* Logger.setChannelFilters(channel, log, display)
  Sets the filters for the specified _channel_.  If _channel_ is not registered (only the 5 default channels are registered by the constructor) it becomes registered and capable of logging.  Iff _log_ is True, then messages in _channel_ will be logged to the log file.  Iff _display_ is True, messages in _channel_ will be printed to stdout.

* Logger.setChannelCollection(channel, collect)
  Sets collection on _channel_.  Channels with collection enabled will record a copy of all messages logged, and dump a copy at the end of the log, when `Logger.close()` is called (messages are also logged normally in the body of the log).  By default only 'ERROR' and 'WARN' have collection enabled.  If _collect_ is True, then collection is enabled for _channel_.  If _collect_ is False, collection is disabled (clearing out any collected messages from this channel if collection was previously enabled)

* Logger.mute(mutee, muter="ANONYMOUS")
  Suppresses any messages from _mutee_ until `Logger.unmute()` is called.

* Logger.unmute(mutee)
  Unmutes the sender _mutee_.  A maximum of 1 message from _mutee_ sent while muting was enabled will be displayed.

##### Default Channels
In addition to supporting any user-created channels, the `Logger` class supports 5 built-in channels:
* ERROR: For logging errors and exceptions
* WARN: For logging warnings or minor errors
* INFO: For logging informative, and human-readable information
* DEBUG: For logging messages useful to debugging
* DETAIL: For logging extremely detailed information regarding program function

Each channel also has a constant set at the class level to use as input for the constructor's log\_level and stdout\_level arguments:
* LOGLEVEL_ERROR: Logs/prints only errors
* LOGLEVEL_WARN: Logs/prints errors and warnings
* LOGLEVEL_INFO: Logs/prints errors, warnings, and info
* LOGLEVEL_DEBUG: Logs/prints errors, warnings, info, and debug info
* LOGLEVEL_DETAIL: Logs/prints all messages to the 5 standard channels

And the additional level:
* LOGLEVEL_NONE: Do not log or print any messages to the 5 standard channels