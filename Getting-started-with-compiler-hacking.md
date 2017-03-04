# Getting started with compiler hacking

## Introduction

The compiler is a large, important project, getting started hacking on it can be an adventure.
Below are some notes to help you get started:

## Getting up and running

### 1. Clone scala (mainline or your fork)

`git clone https://github.com/scala/scala.git`

### 2. Go into your checkout

`cd scala`

### 3. Create intellij project file (do not just try and open the build.sbt directly)

`sbt intellij`

### 4. Open `src/intellij/scala.ipr`

### 5. To build a packaged version of Scala

`sbt 'set scalacOptions in Compile in ThisBuild += "-optimise"' dist/mkPack`

Note, if you are testing anything performance related you want the -optimise part, otherwise if you compare against stock scala you will see large performance differences.

### 6. To run you project against your new version of scala:

e.g. compiling akka-actor

`sbt ++2.12.1=<your scala workspace>/build/pack clean akka-actor/compile`

This tells sbt to use your version of scala as 2.12.1 - all other dependencies will be resolved using a 2.12.1 version number.

### 7. Running the tests:

`sbt test`

`sbt partest`

More info at https://github.com/scala/scala

** Creating a benchmark

