## SEARCH_RANGE
The `agutil` module includes the class, `search_range`.
A `search_range` class instance keeps track of a set of numerical ranges.
Any number of ranges can be included or excluded from the instance.
A single point, or range of points can be checked against the instance for intersection.
Multiple instances can be combined with union, difference, and intersection operators to produce new `search_range` instances.
The set of points in the search range is implemented as a bitset for efficiency

###### API
* search\_range(start=0, stop=0, fill=True) _(constructor)_
  Creates a new `search_range` instance with the range [_start_, _stop_) included
  `search_range.check(i)` will return True for any point within [_start_, _stop_)

* search_range.add_range(start, stop)
  Adds the range [_start_, _stop_) to the set of points in the search range

* search_range.remove_range(start, stop)
  Removes the range [s_tart_, _stop_) from the set of points in the search range

* search_range.check(coord)
  Returns True if _coord_ exists within the set of points included in the search range.
  Returns False otherwise

* search_range.check_range(start, stop)
  Returns True if any point within the range [_start_, _stop_) is included in the search range.
  Returns False otherwise

* search_range.union(other)
* search_range.difference(other)
* search_range.intersection(other)
  Returns a new search_range whose set of points is the result of the union, difference, or intersection (respectively) of this search_range and _other_.
  These methods can also be accessed through the following binary operators:
    * Union: _a|b_   _a+b_
    * Difference: _a-b_
    * Intersection: _a&b_   _a*b_

* search\_range.\_\_iter\_\_() _(iteration)_
  search_ranges support iteration, which produces a sequence of points included in the range

* search_range.gen_ranges()
  Returns a generator which yields pairs of [start, stop) coordinates for each continuous set of points in the range

* search_range.range_count()
  Returns the number of points included in the range

* search\_range.\_\_str\_\_()
  Produces a string which lists the ranges produced by gen_ranges()

* search\_range.\_\_repr\_\_()
  Produces a string which lists each point included in the range

* search\_range.\_\_bool\_\_()
  Returns True if there is at least one point included in the range