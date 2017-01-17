# scalac_perf 
This is a project focussed on performance improvements to the scalac compiler, whether in the compiler itself or in the libraries it calls, or in how to tidy up the code. really anything to make the process of running scalac on a large project faster

This wiki is intended to be dynamic and a first source of what is going on and what are ideas that may provide some benefit. All ideas are welcome. 

It is hoped that the ideas will get investigated and turn into issues, branches and PRs to be pushed back the main scala repo, so if you want to pick up an idea or work on it mention this in the wiki so other can assist

***
# Work in progress
## scalac
### Linker
Status - in branch https://github.com/rorygraves/scalac_perf/tree/linker

This is aimed at producing and using a linker format for scalac, so scalac doesn't have to open and parse lots of class files in lots of jars. It should eventually enable overlapping compilation of dependent projects. More information is on the detail page LinkerInfo [Linker](Linker)

## Library
### List filter
Status