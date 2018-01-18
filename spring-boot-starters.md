# Spring Boot Starters

[[Alternative Baeldung Notes|spring boot baeldung notes]]  

## Pro Spring Boot > Extending Spring Boot Apps

Spring Boot created a pattern for reusable components - AutoConfiguration.  This pattern makes Spring Boot modules reusable.  This is the ___Starter___ pattern.

### Example Setup

We will want three (3) modules.

*  spring-boot-journal: This is the project worked on in the book, but in reality it is any project.
*  journal-spring-boot-starter: Defines the journal module.  Every time you want to include the journal, you need this starter.
*  journal-spring-boot-autoconfigure: This brings the journal to life by using AutoConfigure to set up the journal in another project.

### Getting started

I did not want to type this all in, so I used the following to clone just the particular project from the Pro Spring repo:

```
git clone https://github.com/felipeg48/pro-spring-boot.git
cd pro-spring-boot/ch14
git filter-branch --prune-empty --subdirectory-filter ch14/journal master
```

The last command will 