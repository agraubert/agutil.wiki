## parallel.IterDispatcher
`agutil.parallel.IterDispatcher` which is derived from the old
`agutil.parallel.Dispatcher`. It takes a function and iterables of arguments and
then dispatches background calls and iterates over results as they become available

##### API
* IterDispatcher(_func_, \*_args_, _maximum_=`15`, _workertype_=`WORKERTYPE_THREAD`, \*\*_kwargs_): _(constructor)_

  Constructs a new `IterDispatcher` (similar to the old `Dispatcher` object).
  _func_ is the function to be run in the background. _maximum_ is the maximum
  number of background workers that will be allowed to run at once. _workertype_
  sets the type of workers that will be used (threads or processes) and can be any
  class which follows the Worker interface, but it is recommended that you use
  `ThreadWorker` or `ProcessWorker` (provide the class name as the parameter, do not
  provide a class instance).
  The remaining _args_ and _kwargs_ should match the call signature of _func_,
  except that instead of providing single arguments, you should provide **iterables**
  of arguments (and keyword arguments). The iterables will be used to dispatch workers
  in the background, in the order that arguments appear in the iterables

* IterDispatcher.run()
* IterDispatcher.dispatch()

  Begins the execution of the function and returns a **generator**. Once this method
  is called, the `IterDispatcher` will begin pulling arguments out of the argument
  iterables provided in the constructor and start dispatching workers up to the
  maximum allowed number. The generator will yield results from the background
  workers **in the order calls were dispatched**, not in the order that workers
  finish. If an exception is raised during one of the background calls to the function,
  the `IterDispatcher` will raise that exception when it is time to yield the result
  from that particular execution. If an exception is raised (either by a background
  worker, or by the `IterDispatcher` itself) the `IterDispatcher` will halt, and
  no more work will be completed.

* IterDispatcher.\_\_iter\_\_(): _(Iteration)_

  Yields results from `IterDispatcher.run()`. This allows you to construct and
  immediately iterate over an `IterDispatcher`

* IterDispatcher.is_alive():

  Returns True if the `IterDispatcher` is still running

## parallel.DemandDispatcher
`agutil.parallel.DemandDispatcher` implements the dispatching
logic of `agutil.parallel.parallelize2` which was previously contained in the function
itself

##### API
* DemandDispatcher(_func_, _maximum_=`15`, _workertype_=`WORKERTYPE_THREAD`): _(constructor)_

  Constructs a new `DemandDispatcher`. _func_ is the function to be executed and
  _maximum_ is the maximum number of background workers which can be executed at
  one time. _workertype_ sets the type of workers that will be used (threads or
  processes) and can be any class which follows the Worker interface, but it is
  recommended that you use `ThreadWorker` or `ProcessWorker` (provide the class
  name as the parameter, do not provide a class instance).

* DemandDispatcher.dispatch(self, \*_args_, \*\*_kwargs_):

  Dispatches a new call to the function provided in the constructor. Immediately
  returns a callback object. Call the callback object to wait for and return the
  result of calling `func(*args, **kwargs)`. If an exception is raised during the
  background execution of the function, it will be raised here. Unlike `IterDispatcher`
  an exception encountered during background execution **will not** halt the execution
  of the `DemandDispatcher`. It is the programmer's responsibility to call
  `DemandDispatcher.close()` when finished. Exceptions encountered by the dispatcher
  itself will, however, halt the `DemandDispatcher` (no need to call `close()`).

* DemandDispatcher.close():

  Halts background workers and waits for cleanup tasks to complete

## parallel.ThreadWorker
`agutil.parallel.ThreadWorker` implements the thread management
previously used in `agutil.parallel.Dispatcher` with the goal of allowing more
modularity at the dispatcher level. `ThreadWorker` is best suited for IO-bound
tasks (reading files, executing shell commands, etc). For CPU-bound tasks, use a
`ProcessWorker`

**Note:** Thread-based parallelization is not suited for CPU-bound tasks

##### API

* ThreadWorker(_maximum_): _(constructor)_

  Constructs a new `ThreadWorker`. _maximum_ sets the maximum number of threads
  which can be executed at once

* ThreadWorker.dispatch(_func_, \*_args_, \*\*_kwargs_):
* ThreadWorker.work(_func_, \*_args_, \*\*_kwargs_)

  Queues a call to `func(*args, **kwargs)` with the `ThreadWorker`. This function
  immediately returns a callback object. Calling the callback object waits for and
  returns the result of `func(*args, **kwargs)`, or raises the exception encountered
  during the execution of that function. The `ThreadWorker` takes care of starting
  and stopping threads, and will dispatch the call once the number of active workers
  is below the maximum set in the constructor. The callback object has the following attributes:
    * `func` : The function executed
    * `args` : The positional argument given
    * `kwargs` : The keyword arguments given
    * `poll` : A function which returns True if the function has completed execution and is ready to return a result

* ThreadWorker.close():

  Shuts down the `ThreadWorker`. No more calls can be dispatched after calling
  this method. It is the programmer's responsibility to call this function when
  finished with the `ThreadWorker`

* ThreadWorker.is_alive():

  Returns True if this `ThreadWorker` has not been closed

## parallel.ProcessWorker
`agutil.parallel.ProcessWorker` implements a process
management backend for Dispatchers using `multiprocessing.Pool`. `ProcessWorker`
is best suited for CPU-bound tasks (mathematics, string manipulation, etc). `ThreadWorker`
is recommended for IO-bound tasks as `ProcessWorker` will carry a heavier overhead
per-worker.

##### API

* ProcessWorker(_maximum_): _(constructor)_

  Constructs a new `ProcessWorker` and creates a process pool using the assigned
  _maximum_ number of processes. **Be mindful of your hardware**; creating a
  `ProcessWorker` with more processes than there are available processor cores in
  your computer will cause performance drawbacks in both python and your system
  as a whole

* ProcessWorker.dispatch(_func_, \*_args_, \*\*_kwargs_):
* ProcessWorker.work(_func_, \*_args_, \*\*_kwargs_)

  Queues a call to `func(*args, **kwargs)` with the `ProcessWorker`. This function
  immediately returns a callback object. Calling the callback object waits for and
  returns the result of `func(*args, **kwargs)`, or raises the exception encountered
  during the execution of that function. The `ProcessWorker` takes care of submitting
  the call to the underlying pool, which will be executed when one of the processes
  in the pool becomes available. The callback object has the following attributes:
    * `func` : The function executed
    * `args` : The positional argument given
    * `kwargs` : The keyword arguments given
    * `poll` : A function which returns True if the function has completed execution and is ready to return a result

* ProcessWorker.close():

  Shuts down the `ProcessWorker`. No more calls can be dispatched after calling
  this method. It is the programmer's responsibility to call this function when
  finished with the `ProcessWorker`

* ProcessWorker.is_alive():

  Returns True if this `ProcessWorker` has not been closed

##### Worker Interface
The following is a generic specification for any class which aims to provide a worker
backend for the parallelization system

* Worker(_maximum_) _(constructor)_

  The constructor should take a _maximum_ argument which sets the maximum number
  of jobs which may be run at a time. The Worker is expected to enforce this policy
  and not to actively execute more jobs than the _maximum_

* Worker.work(_func_, _\*args_, _\*\*kwargs_)

  Queues a call to `func(*args, **kwargs)`. The worker is expected to handle jobs
  on its own in such a way that there are never more than the set _maximum_ number
  of active jobs. This method should return a callable which, when called, returns
  the value of `func(*args, **kwargs)` or raises the exception encountered during
  the execution of that call.

* Worker.close()

  It is expected that after calling this function, the worker should no longer accept
  new jobs via `work()`. It is up to the implementation on how this is accomplished
  and whether or not subsequent calls to `work()` raise an exception or return some
  other value. The worker _may_, but is not required to, call this function in `__del__()`

* Worker.is_alive()

  This function should return `True` before `close()` has been called, and `False`
  after.