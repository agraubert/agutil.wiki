## agutil.parallel.Dispatcher

**Note:** Due to
[inherent issues with CPython](https://wiki.python.org/moin/GlobalInterpreterLock),
this system is not suited for CPU bound tasks. I/O bound tasks will, however, be able
to benefit from thread-based parallelization.

This class takes a function and iterables of arguments to dispatch calls to the function
on background threads. The Dispatcher will execute calls the function using arguments
extracted from the iterables provided until one or more of the iterables is empty.
Multiple threads may concurrently iterate over the Dispatcher, or iterate over it
after it finishes running, but the Dispatcher cannot be restarted.  Re-iterating
over the Dispatcher will yield the same results

### Example:
* If you have a function _foo(n)_ which takes a single argument _n_ and you need
it to be called on 1, 2, and 3, you could make a dispatcher with:
`Dispatcher(foo, [1,2,3])` which would prepare three threads to call _foo(1)_,
_foo(2)_, and _foo(3)_, respectively.

##### API
* Dispatcher(_func_, _\*args_, _maximum=15_, _\*\*kwargs_): _(constructor)_

  Constructs a new Dispatcher.  _func_ is the function to run in the background.
  _maximum_ is the maximum number of background threads that are allowed to run at
  the same time (the `Dispatcher` will take care of starting and stopping threads
    as needed). The remaining _args_ and _kwargs_ provided should match the call
  signature of _func_, except that instead of providing single arguments, you should
  provide **iterables** of arguments.  The iterables will be used to dispatch threads
  in the background, in the order that arguments appear in the iterables.

* Dispatcher.run():

  Begins execution of the `Dispatcher` and returns a **generator**. Once this method
  is called for the first time, the `Dispatcher` will begin pulling arguments out
  of the iterables and start background threads up to the maximum allowed number.
  On subsequent calls to `run()`, the `Dispatcher` will immediately yield the same
  results out of its cache. If an exception is raised in one of the background threads,
  the thread will return the exception (the `Dispatcher` will raise this exception
  when it encounters it during iteration) and halt. Note that if the raised exception
  is not caught, the `Dispatcher` will halt (just as if you would expect if a function
  raised an exception in a loop). If an exception is raised in `run()` during iteration,
  it will stop the `Dispatcher`; no more threads will be started, but threads which
  were already started will continue until they exit normally.
  `Dispatcher` makes the following guarantee about
  threads and return values:

  **Dispatcher return guarantee:** `Dispatcher` guarantees that threads will be started
  in the same order that arguments appear, and that data is returned by the generator
  in that same order. This has two consequences:
  * Threads may not finish in any particular order

    Due to the nature of threads, `Dispatcher` makes no guarantee regarding when
    any particular call to the function will finish.

  * Data may not be returned as soon as it is available

    To maintain the guarantee that data is returned in the correct order, the generator
    will block and wait for the right call to finish before yielding a value.

* Dispatcher.\_\_iter\_\_(): _(iteration)_

  Yields results from `Dispatcher.run()`.  This allows you to construct and immediately
  iterate over a `Dispatcher`.

* Dispatcher.isAlive():

  Returns True if the `Dispatcher` is still running
