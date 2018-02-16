# Gradle Basics

## Purpose

Gradle is not for code writing.  It exists to manage the dependencies of our application once we are done writing it, as well as to compile our artifacts.  It builds the artifacts (JARs, WARs, APKs).

Gradle doesn't use XML like Maven, but uses a DSL as well as Groovy as a language to describe the required build instructions.  The developer(s) use the DSL and Groovy to create a build.gradle file.  Gradle parses the build.gradle file to build a DAG (Directed Acyclic Graph) of the application and its dependencies so that the tasks can be constructed.  Gradle then executes the tasks in the order it has calculated to build output, saving the output. 

The Gradle tasks are functional - so if the output of some task is the same as the original output, the rest of that operation will produce the same output and therefore can be skipped.



