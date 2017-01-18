
# Library WIP 

generally small point fixes

### List mapConserve
Status - in branch https://github.com/rorygraves/scalac_perf/tree/2.12.x_mapConserve

PR to scala repo - https://github.com/scala/scala/pull/5650 

When a list is map the original implementation eagerly creates a builder appending results and eventually calls build to create the results
It turns out that the compiler does a lot of this. This was spotted as a hot method for object allocation

### List filter
Status - in branch https://github.com/rorygraves/scalac_perf/tree/2.11.x_filter_opt

PR to scala repo https://github.com/scala/scala/pull/5653

When a list is traversed with filter/FilterNot  the original implementation eagerly creates a builder appending results and eventually calls build to create the results
Sometimes the list is empty, or contains a common tail of the original list, or even is the same list unchanged. This chnage optimises these code paths the reduce the cpu and memory used
It turns out that the compiler does a lot of this. This was spotted as a hot method for object allocation

### Array slice 
Status - in branch https://github.com/rorygraves/scalac_perf/tree/arraySlice

PR to scala repo https://github.com/scala/scala/pull/5652 

Scala provides enhanced Array support that includes the full collection API, via ArrayOps and WrappedArray. The block copy methods (like take, slice etc) 
use the standard builder/iterator pattern to build the new data. This simple fix uses the System.arraycopy instead, just like StringOps did already

This was spotted when looking atthe way that GenASM stores the pickled info using take

### Symbol marking
Status - in https://github.com/scala/scala/compare/2.12.x...rorygraves:2.12.x_symbol_marking

PRed to scala repo https://github.com/scala/scala/pull/5651 

improve the efficiency of the way that symbols are marked. less temporary object creation