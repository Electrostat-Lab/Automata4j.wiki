This page describes the use of Automata4j to implement both forms of Finite-State-Automata, the Non-deterministic, and Deterministic patterns.

This tutorial discusses the following: 
- [x] Create a Gradle project and add the dependencies.
- [x] The non-deterministic pattern (NDFSA).
- [x] The deterministic pattern (DFSA).
- [x] Injecting an NDFSA path into the DFSA pattern.

1) Create a Gradle project and add the dependencies:
```bash
# initialize a gradle project and build
$ gradle init # select Java and JUnit
$ ./gradlew build
```
```java
// add the Gradle dependency in build.gradle file
plugins {
    id 'application'
}

application {
    mainClass = 'com.example.Main'
}

repositories {
    // Use Maven Central for resolving dependencies.
    mavenCentral()
}

dependencies {
    implementation "io.github.software-hardware-codesign:automata4j:1.0.0-pre-alpha"
}
```
```bash
# download the binaries and re-build the project
$ ./gradlew build
```

2) The non-deterministic pattern (NDFSA):
Recall, 


```java
```

3) The deterministic pattern (DFSA): 


4) Injecting an NDFSA path into the DFSA pattern: 