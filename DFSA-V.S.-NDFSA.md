There are two common forms of State-Machines, the first one is known as the **_deterministic Finite-State-Automaton_**, which involves _only and only_ a single determined successor transition path between each 2 states. Moreover, a transition must be specified for each input value.

The second one is known as the **_non-deterministic Finite-State-Automaton_**, which involves other alternative ways of defining transition paths including, but not limited to, multiple successor paths, and no input value for a transition (null-transitions).

NDFSA helps to build simpler transition graphs, in which any rule can be applied and states can have more than one successor transition and even multiple input values.

NDFSA adds the value to easily define recognizable patterns (e.g: set of strings, or even a set of solutions to a logical system), a recognizable pattern is defined by following one of the valid paths defined by this FSA state diagram, thus a single NDFSA pattern can define a subset of recognizable patterns (think of a game state with a tweakable subset of sequential actions).

On the other hand, DFSA has a verbose and strict logic pattern, however, both provide equivalent values and conversion between both can be done easily, in the next chapter, we will discuss some good techniques to convert from a NDFSA to a DFSA; because DFSA is direct, verbose and strict and usually simple in its transitions, sometimes it's feasible.