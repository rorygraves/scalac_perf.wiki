
# Library WIP 

generally small point fixes

### Implicit complexity count optimisation
Rory to PR
### List() performance check
 ?
### Avoid creating boxed Depth - PRed to scala/scala

Depth.max boxes to do comparison
Code available at https://github.com/rorygraves/scalac_perf/tree/2.12.x_depthboxing
This avoid the boxing - however we are unable to create a benchmark to show the difference as test/benchmark will not compile the code.

### Regex.unapply

Rory to PR - other Regex methods?

I've spent some time on it and did not find anything to do :(. All tested optimizations was bit slower.
(Kris from scalasphere). 

### Review all zipWithIndex usage in compiler

e.g. BCodeHelpers.emitParamAnnotations  generates waste to index each element

### Inform should inline and be a lambda?


***


### List mapConserve - *MERGED*

When a list is map the original implementation eagerly creates a builder appending results and eventually calls build to create the results
It turns out that the compiler does a lot of this. This was spotted as a hot method for object allocation

### List filter/filterNot - *MERGED*

Merged:  https://github.com/scala/scala/pull/5664 

When a list is traversed with filter/FilterNot  the original implementation eagerly creates a builder appending results and eventually calls build to create the results
Sometimes the list is empty, or contains a common tail of the original list, or even is the same list unchanged. This change optimises these code paths the reduce the cpu and memory used
It turns out that the compiler does a lot of this. This was spotted as a hot method for object allocation

### Array slice - *MERGED*

PR to scala repo https://github.com/scala/scala/pull/5664 

Scala provides enhanced Array support that includes the full collection API, via ArrayOps and WrappedArray. The block copy methods (like take, slice etc) 
use the standard builder/iterator pattern to build the new data. This simple fix uses the System.arraycopy instead, just like StringOps did already

This was spotted when looking at the way that GenASM stores the pickled info using take

### Symbol marking - *MERGED*

Merged -  https://github.com/scala/scala/pull/5651 

improve the efficiency of the way that symbols are marked. less temporary object creation

### Map.contains - *done elsewhere*

Map.contains defers to map.get.isDefined() which is bad.

Superseded by https://github.com/scala/scala/commit/44f2f0db98487fcc5c515a18b7aeee53e0bb9d52


