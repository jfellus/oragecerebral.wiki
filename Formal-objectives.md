# Formal Objectives

The four above-described pillars (modeling paradigm, descriptive formalism, implementation framework and evaluation protocol) are developped into the following main objectives : 

## Modeling paradigm

A robot is not simply a program, nor a jointed body. It has to be taken and designed as a hybrid system. Hybrid systems are particularly awkward to design : the specific expressivity of the modeling paradigm largely determines the actual behavior of the designed system. This is why adopting a common modeling paradigm is so hard and crucial to collectively design coherent complex systems. Most modeling paradigms are restricted to a single organisation. The dramatic consequence is that research is not reproducible unless models are translated from one paradigm to another. Unfortunately, behaviors are not invariant to model translation. This is why a system is so different from a program.

Here is an attempt to define such a modeling paradigm, based on what we'd commonly agree upon : 

#### RULE 1 : An autonomous robotic system can be fully and accurately described by a graph.
A robotic system is then exhaustively described as a couple `(M,L)` where `M` is a set of modules and `L` a set of links. Modules and links can have various properties (type, name, parameters, data, ...).
This implies the following 
* A system can be exactly synthesized from its graph transcription
* We are guaranteed that two systems will behave indentically provided that their graphs are equal. 
* A system can be completely saved and reloaded as a file from its graph representation.


###### QUESTION 1 : Are modules functions or processes ?

We define two module categories : 

1. Functions : they just map some inputs to some outputs. Example : Summing two signals is a function.
2. Processes : they are special functions that add a notion of time. Example : A 10Hz clock is a process. 

Unlike processes, functions don't have there own "life", that is, they are only triggered by incoming signals, whereas process can spontaneously trigger signals (this requires scheduling rule, _e.g._, 10Hz). 

Clearly, a function will only be executed if it is connected to a input process, eventually through other functions. 

When a system contains a single process, it behaves exactly as a standard program in any procedural language.
When a system contains several connected components each having exactly one process, we have a multi-process system where processes are independant.
In the general case, 

Processes and simple functions must be formally distinguished in the system design.



### QUESTION 2 : Are links relations or channels ?

## Descriptive formalism

## Implementation framework

## Evaluation protocol
