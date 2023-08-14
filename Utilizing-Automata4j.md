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

* Recall, a SpaceShip traveling from point A to point B with speed [x].
* Recall, point A is an Engine Start state, and point B is a Docking state.
* Recall, the path marked from point A to point B is the transition path with an input value [x] representing the speed of the SpaceShip.
* An NDFSA pattern can have multiple start states and doesn't assert the uniqueness of a transition path, which means a transition path from point A to point B with an input value [x] may repeat without any runtime consequences.
* In this case, if a transition path is defined from point B back to point A with speed [x], the SpaceShip can return back from point A to point B using the previous transition path without any runtime consequences.

> To implement this in a Game Loop using an NDFSA pattern, the following implementation routines are available:      
> - Use a `Transition` object with a Next State assigned as the start state (Point A), and a `TransitionalListener` to assign the concurrent state (Point B) when the transition to the start state has been completed. 
```java

```
> - Use a `TransitionPath` object with 2 AutoStates, a present state, and a next state, the `TransitionalManager` assigns and transits to the present state and then assigns the next state, but it will never transit to the next state unless an explicit dispatch to the transit function is invoked in a registered `TransitionalListener` object.


```java
```

3) The deterministic pattern (DFSA): 


4) Injecting an NDFSA path into the DFSA pattern: 

5) For advanced usages, see the examples: 
