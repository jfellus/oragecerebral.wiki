# Formal Objectives

The four above-described pillars (modeling paradigm, descriptive formalism, implementation framework and evaluation protocol) are developped into the following main objectives : 

## Modeling paradigm

A robot is not simply a program, nor a jointed body. It has to be taken and designed as a hybrid system. Hybrid systems are particularly awkward to design : the specific expressivity of the modeling paradigm largely determines the actual behavior of the designed system. This is why adopting a common modeling paradigm is so hard and crucial to collectively design coherent complex systems. 

Most modeling paradigms are restricted to the scope of a single organisation. The dramatic consequence is that research is not reproducible unless models are translated from one paradigm to another. Unfortunately, behaviors are not invariant to model translation. This is why a system is so different from a program.

Here is an attempt to define such a modeling paradigm, based on what we'd commonly agree upon : 

> Assumption 1 : An autonomous robotic system can be fully and accurately described by a graph.

A robotic system is then exhaustively described as a couple `(M,L)` where `M` is a set of modules and `L` a set of links. Modules and links can have various properties (type, name, parameters, data, ...).
This implies the following :
* A system can be exactly synthesized from its graph transcription
* We are guaranteed that two systems will behave identically provided that their graphs are equal. 
* A system can be completely saved to and reloaded from a file from its graph representation.


###### QUESTION 1 : Are modules functions or processes ?

A classical program can be represented by a call graph where modules are functions and links represent data pushed on the stack. In this classical framework, modules are nested structures, namely, each function is itself defined as a call graph of functions. 


> *Definition 1* : A *function* is a mapping of some inputs to some outputs with fixed IO number and types (prototype). 

Leaf modules are restricted to the instruction set of the machine (usually a very limited set of atomic operations). Instruction sets are rigorously designed to respect Turing completeness, that is, any decidable problem can be solved by some program solely made of these instructions. 
Programs are executed by propagating data through the graph in a sequential breadth-first manner. This requires any entry point that triggers the first function call (`main()`). _Sensu stricto_, programs doesn't encompass concurrency, parallelism and asynchronous relationships between functions. Dedicated primitive must be externally provided by Operating Systems to allow several processes to run at the same time (`fork`,`pthread_create`,_etc_ are not just functions !)

The imperative notion of "function" is in contrast with the mathematical concept of "function" that doesn't define a specific scheduling : we only known that computing the outputs requires the inputs to be already defined. In a mathematical functional graph, links thus carry *dependency* relations, which is far more general than *dataflow* relations (implicitly carrying temporal relations). The notion of "process" is thus perfectly separated from the notion of "function", because processes define a specific temporal organisation of several functions. 

> Definition 2 : A process defines a temporal organisation of several functions.

In a imperative program, programming conventions implicitly merge these two notions into a "computable" form that can be handled by a Turing machine (see Example 1).

![Example 1 : Procedural function vs Math process](math.jpg)

Because functional dependencies and temporal organisation are deeply intertwined in these procedural languages, designing a multi-process system with many concurrent parts with asynchronous relations is a tedious (if not impossible) task.

We can thus see the stronger power of the well-separated notions of "function" and "process" in a mathematical framework. 


###### The "computation takes time" dilemma 

Still, not all mathematical functions are "computable", others are "intractable". To be realizable in a contemporary processor, a function must be transformed into a call graph of atomic processor instructions (an algorithm). However, there is no notion of computation time (or cost) for mathematical functions. It is always assumed that a function is instantaneously computed and is thus time-agnostic. This has a very strong consequence in terms of modeling. 

In a mathematical world, there is no problem if we define a function that depends on two distinct (and asynchronous) processes (see Example 2). Without any ambiguity, the function's output instantaneously changes when one or more inputs change. Unfortunately, in the real computational world, computing a function takes time ; we then face a Cornelian dilemma : 


* **Asynchronous strategy** : Either we try to compute the function as fast as we can, but if the inputs change at a faster rate than the computation timelapse, we may loose information. Therefore, the function's result is not always equal to its mathematical definition. We refer to this strategy as "asynchronous".
* **Synchronous strategy** : Or we can slowdown the input processes to allow the function to be always computed in time. In that case, the function's result is always equal to its mathematical definition, but the temporal organisation of the processes become dependent on a downstream function ! Formally, this would mean that the process timing law is then a function of the function, which results in a much more complicated mathematical model that is not equivalent at all to the initial graph. 

Both computational solutions are not mathematically correct. Consequently, we must deliberately choose a paradigm such that : 

1. The mathematical strength of function/process separation is preserved.
2. A system is never expressed in a purely mathematical form, otherwise its real computational behavior isn't well defined (because of the "computation takes time" dilemma). 
3. Links express either functionnal (asynchronous) or temporal (synchronous) dependencies. Sequentiality and concurrency must both clearly appear when looking at the graph.


#### Typology

This stated, 

![](inprocess.jpg)
Two independent processes.

![](singleprocess.jpg)
Adding a synchronous link turns these two processes into a single one.

![](async.jpg)
Two process can communicate through asynchronous links.



> * **Procedural link** : 
>      Sequential breadth-first compilation (PGCC)
>      Fully optimized (via GCC : vectorisation, derecursion, register variables, template simplifications ...)
> * **Asynchronous link** :
>      Independent processes with shared memory segments 
>      Double/Triple buffering
> * **Synchronous link** : 
>      Distinct processes with FIFO clock synchronisation and shared memory segments


#### Integrated development environment (IDE)



## Descriptive formalism

## Implementation framework

## Evaluation protocol
