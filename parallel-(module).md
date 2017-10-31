## agutil.parallel (module)
**Note:** Due to
[inherent issues with CPython](https://wiki.python.org/moin/GlobalInterpreterLock),
this system is not suited for CPU bound tasks. I/O bound tasks will, however, be able
to benefit from thread-based parallelization.

**Warning:** `agutil.parallel.parallelize2` is not suitable for recursive functions. If a function recursively calls itself and then uses the callback to wait for the value, the called function may block forever. See explanation below for details.

##### API
* agutil.parallel.parallelize(_func_):

  Decorates _func_ and returns a function with an identical signature, except that
  in place of each argument or keyword argument, you should provide an iterable of
  arguments instead. The iterables will define the different calls made to _func_.
  The decorated function will return a **generator** which yields values **in order**
  (see the dispatcher return guarantee, below) from the background calls. The generator
  will call _func_ until the one of the argument iterables is exhausted. You may
  optionally call parallelize with a _maximum_ argument (ie: `@parallelize(10)` vs `@parallelize`)
  to change the maximum number of allowed threads.

* agutil.parallel.parallelize2(_func_):

  Decorates _func_ and returns a function which dispatches calls on background threads.
  `parallelize2` is provided as a similar system with a slightly different flavor.
  Instead of providing all arguments up front (`parallelize` and `Dispatcher`)
  the decorated function can be called whenever needed with whatever arguments.
  The decorated function will return a callable object that, when called, waits
  for the result from the associated call to _func_ to return, then returns that
  value (or raises the exception raised in _func_). You may optionally call parallelize2
  with a _maximum_ argument (ie: `@parallelize2(17)` vs `@parallelize2`)
  to change the maximum number of concurrent executions of _func_ (default is 15).
  **Note:** `parallelize2` may encounter a substantially larger system overhead
  than `parallelize` or `dispatcher` when calling _func_ many (>100) times

### Example: parallelize vs parallelize2
These two decorators provide essentially the same system of parallelization, with
slightly different flavors.  Given two functions `foo` and `bar`:
```python
@parallelize
def foo(n):
  #Do some work
  return results

@parallelize2
def bar(n):
  #Do the same work
  return results
```

Both `foo` and `bar` will perform the same tasks in roughly the same amount of time,
the only difference being how the functions are invoked.

```python
#get a list of results from foo, using parallelize
results_1 = [x for x in foo(range(100))]

#Start all the threads for bar, using parallelize2
tmp = [bar(x) for x in range(100)]
#Now wait for and retrieve the results
results_2 = [callback() for callback in tmp]
```

### When to use parallelize vs parallelize2

Both functions have advantages and disadvantages.

@parallelize is useful in the following conditions:
* You know exactly how many times you will call the function and you know what the arguments will be for each call
* You are going to iterate over the results

@parallelize2 is useful in the following conditions:
* You cannot determine in advance how many times the function will be called
* You may not need to iterate over the results, but simply need the results at some later point in time
* The function is not recursive


### parallelize2 recursion issues:
`agutil.parallel.parallelize2` enforces a maximum thread count (per-function) by putting threads to sleep until one of the running threads finishes. If a recursive function calls itself, it will immediately return the callback (standard behavior of parallelize2). However, if the maximum thread count has been reached, the thread for the recursive call will be put to sleep immediately. If the calling function then uses the callback to wait for the value, it may block forever unless another thread finishes:
```python
@agutil.parallel.parallelize2
def func(args):
    # While this function is working, other calls to func()
    # fill up the remaining thread slots so future calls to func()
    # will be put to sleep until threads start finishing
    callback = func(args) # recursively call func()
    # This call to func is immediately put to sleep since the maximum
    # thread count has been reached.
    callback() # wait for the result
    # Unless one of the other threads finishes, the above function will block
    # forever

# For this specific example, calling func() will block forever on one call
# as the recursive calls take up thread slots until they start being put to sleep

func()() # blocks forever
```

`agutil.parallel.parallelize` can be used in recursive functions because the thread count is specific to each invocation, so a recursive call uses its own thread pool