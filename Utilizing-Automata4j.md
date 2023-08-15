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
    implementation "io.github.software-hardware-codesign:automata4j:1.0.0-alpha"
}
```
```bash
# download the binaries and re-build the project
$ ./gradlew build
```

2) The non-deterministic pattern (NDFSA):

* Recall, a SpaceShip traveling from point A to point B with speed [x].
* Recall, state AB is a travel path state traveling from point A to point B, and state BA is a travel return state traveling from point B back to point A.
* Recall, the path marked from state AB to state BA is the transition path with an input value [x] representing the speed of the SpaceShip.
* An NDFSA pattern can have multiple start states and doesn't assert the uniqueness of a transition path, which means a transition path from state AB to state BA with an input value [x] may repeat without any runtime consequences.
* In this case, if a transition path is defined from state AB back to state BA with speed [x], the SpaceShip can travel back from state AB to state BA using the previous transition path without any runtime consequences.

> To implement this in a Game Loop using an NDFSA pattern, the following implementation routines are available:      
> - Use a `Transition` object with a Next State assigned as the start state (state AB), and a `TransitionalListener` to assign the concurrent state (state BA) when the transition to the start state has been completed. 
```java
/* define an NDFSA manager object */
final TransitionalManager transitionalManager = new TransitionalManager();
/* creates a state defining the transition between the 2 points (A, B) */
/* the input value is of type Speed and the tracer object is of type Vector3f 
   representing the location of the space ship after traveling the required distance */
/* travels from point A to point B */
final AutoState<Speed, Vector3f> stateAB = new TravelPath<>();
/* travels from point B back to point A*/
final AutoState<Speed, Vector3f> stateBA = new TravelPath<>();
/* Assigns the start state */
transitionalManager.assignNextState(stateAB);
/* Use the NDFSA transitional manager to traverse through the states with pre-defined input values */
transitionalManager.transit(new TransitionalListener<Speed, Vector3f>() {
    @Override
    public void onTransition(AutoState<Speed, Vector3f> presentState) {
        /* assigns the next state and starts the transition */
        transitionalManager.assignNextState(stateBA);
        /* transits to stateBA without dispatching an event on finishing transition */
        transitionalManager.transit(null);
    }
}); 
```
> - Use a `TransitionPath` object with 2 AutoStates, a present state, and a next state, the `TransitionalManager` assigns and transits to the present state and then assigns the next state, but it will never transit to the next state unless an explicit dispatch to the transit function is invoked in a registered `TransitionalListener` object.

```java
/* define an NDFSA manager object */
final TransitionalManager transitionalManager = new TransitionalManager();
/* creates a state defining the transition between the 2 points (A, B) */
/* the input value is of type Speed and the tracer object is of type Vector3f 
   representing the location of the space ship after traveling the required distance */
/* travels from point A to point B */
final AutoState<Speed, Vector3f> stateAB = new TravelPath<>();
/* travels from point B back to point A*/
final AutoState<Speed, Vector3f> stateBA = new TravelPath<>();
/* Creates a transition path along points A-B then B-A */
final TransitionPath<Speed, Vector3f> transitionPath = 
                                               new TransitionPath<>("AB-BA Path", stateAB, stateBA);
/* Use the NDFSA transitional manager to traverse through the states with pre-defined input values */
transitionalManager.transit(transitionPath, new TransitionalListener<Speed, Vector3f>() {
    @Override
    public void onTransition(AutoState<Speed, Vector3f> presentState) {
        /* transits to stateBA without dispatching an event on finishing transition */
        transitionalManager.transit(null);
    }
}); 
```

3) The deterministic pattern (DFSA): 


4) Injecting an NDFSA path into the DFSA pattern: 

5) For advanced usages, see the examples: 
