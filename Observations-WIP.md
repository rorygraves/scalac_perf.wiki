# Symbol.ownerChain
Uses of Symbol.ownerChain create a list on each call, but often do an exists or contains call. 
Save garbage and work by creating specialised methods - (e.g. ownerCheckExists(Symbol => Boolean) )
Branch has initial impl for 
https://github.com/rorygraves/scalac_perf/tree/2.12.x_ownerChain

GenSymbols.scala:74 .tail.tail.exists  !!!!!
