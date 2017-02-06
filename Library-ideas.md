# ideas for library improvement
most of thees are around collections, so lets deal with them first
## Collections
* lots of unit and performance tests are needed. Performance test should include memory allocation and size, to try to ratchet this down

### Map and HashMap ( immutable) 

#### Builders
This is not great from a performance perspective. Map and HashMap builder is a simple minimal implementation, wrapping a immutable underlying Map1-4 or HashMap. There are some simple thing that we can do here. This gets used where you build a Map(...) or myMap.map, myMap.toMap etc, so expect it to be hot
* Map4 -> HashMap transition is very bad. Lots of unneeded temporary object allocation
* should have a first class TrieMapBuilder that can build a HashMap (which is a TrieMap). Need to be better for small and large maps
** maybe different builders, or a delegate in the builder. Maybe we could get this from the size hint on a builder, or the source collection as a hint 
* consider if a TrieMap should have mutable fields ( or array data) 

### Other Map implementations 
may be better for different circumstances depending on application. Maybe a Array based HashMap or FingerMap

## Builders
we should be able to detect how much time we spent in builders, transforming code

## zipWithIndex
Is there a better implementation or pattern here? How often is it .zipWithIndex when we could avoid the temp collection
ie just a iterator

    for ((index, value) <- foo.iterateWithIndex)

rather than

    for ((index, value) <- foo.zipWithIndex)

