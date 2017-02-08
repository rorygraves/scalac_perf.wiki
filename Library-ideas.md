# ideas for library improvement
most of thees are around collections, so lets deal with them first
## Collections
* lots of unit and performance tests are needed. Performance test should include memory allocation and size, to try to ratchet this down

### Map and HashMap ( immutable) 

#### Builders
This is not great from a performance perspective. Map and HashMap builder is a simple minimal implementation, wrapping a immutable underlying Map1-4 or HashMap. There are some simple thing that we can do here. This gets used where you build a Map(...) or myMap.map, myMap.toMap etc, so expect it to be hot
* Map4 -> HashMap transition is very bad. Lots of unneeded temporary object allocation. `HashMap + ((key1, value1), (key2, value2), (key3, value3), (key4, value4), (key, value` This creates a list - of tuples, then sends it to a method that takes two parameters + a varargs..... D'OH

* should have a first class TrieMapBuilder that can build a HashMap (which is a TrieMap). Need to be better for small and large maps
** maybe different builders, or a delegate in the builder. Maybe we could get this from the size hint on a builder, or the source collection as a hint 
* consider if a TrieMapBuilder should have mutable fields ( or array data) 
* allow some structural sharing when adding to TrieMaps ( you can add the tree if there are no conflicts ie map1 ++ map2 should be a tree merge. Share the trees is faster and smaller
* allow structural sharing between the builder and the eventual tree (builder ++= map)

### Other Map implementations 
may be better for different circumstances depending on application. Maybe a Array based HashMap or FingerMap

## Builders
we should be able to detect how much time we spent in builders, transforming data

## zipWithIndex
Is there a better implementation or pattern here? How often is it .zipWithIndex when we could avoid the temp collection
ie just a iterator

    for ((index, value) <- foo.iterateWithIndex)

rather than

    for ((index, value) <- foo.zipWithIndex)

