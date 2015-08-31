### Some reflexions about next generation Robotic OS, Neural simulation, Real-time system modeling, from scientific research to industrial development 
A.Blanchard & J.Fellus
***

# Motivations

Modeling, describing and coding complex autonomous robot behaviors is a non-trivial task that requires dedicated software.
Critical features include, but are not limited to : 
* Real-time data processing flow
* Concurrent processes with synchronous/asynchronous data exchanges 
* Sensorimotor loops
* Non-stationary learning
* Multimodality
* Heterogeneous hardware architecture (controlers, CPU, GPU, FPGA, sensors, motors, ...)
* Many levels of design and coding (mechanics, electronics, kernel, drivers, libraries, simulation, behaviors, dynamic system, interaction with environment).

Practionners in robotics and related fields are not always (or always not) good at coding. 
Many other theoretical and technical skills are involved, such as : 
* Behavioral brain modeling
* Experimental psychology 
* Automatic control
* Statistical Learning Theory
* Signal processing and communications
* Computer Vision
* Numerical simulation
* Device drivers
* Realtime OS
* Heterogeneous middlewares (mixed hardware and software tasks)
* Hardware acceleration (GPU, FPGA, ...)

In most of these fields, researchers shouldn't have to write native code to build robot behaviors. They should instead focus on models, architectures, theoretical analyses and experimental studies. 

In industrial areas, people are interested in robust behavior and strong stability guarantees. This requirement often contradicts the idea of emergent, complex, and autonomous behavior preached by most developmental robotics researchers. However, emergent and autonomous behaviors offer a fantastic added value to next generation industrial applications. 



## The virtous loop

For this reason, we (A.Blanchard & J.Fellus) believe that academic research and robotics industry should maintain a permanent innovation network, so that : 

1. Researchers propose novel models with strong theoretical foundations to the industry. This way, novelty is smoothly turned into innovative products and services.

2. Industrials stabilise and optimize the models, integrating the end-user's feedback. Together with the precious data collected from a real user world, the fine-tuned models can then be used by the researchers to assess the validity of desired behaviors, make finer theoretical predictions and can serve as stabilized tools to build new models from. 


## Four pillars

These are very general (and misty) motivations. Concretely, we claim that such a virtous loop can't be obtained without a *common software tool*.  By common software tool, we mean : 
* A common *modeling paradigm* through a Integrated Development Environment (IDE)
* A common *descriptive formalism* through a normalized Technical Documentation Repository (TDR), made of scientific articles, internal technical reports, but NOT code documentation. It should be handled by most people _interested in understanding what is going on, but not necessarily contributing to it_.
* A common *implementation framework* allowing anyone to contribute new functionnalities and create a whole system out of them in his favorite programming language. 
* A common *behavioral evaluation protocol* through a well-defined experimental methodology that suits both academic practices and industrial requirements.

We consider that current tools sharing this aim are not satisfactory. 

This wiki is thus the place for preliminary discussion of a brand new software toolset respecting these motivations. 
Feel free to contribute to the debate !












# Formal Objectives

The four above-described pillars (modeling paradigm, descriptive formalism, implementation framework and evaluation protocol) are developped in the following main objectives : 

## Modeling paradigm

A robot is not a program, nor a jointed body. It has to be taken and designed as a hybrid system. Hybrid systems are particularly awkward to design : the specific expressivity of the modeling paradigm largely determines the actual behavior of the designed system. This is why adopting a common modeling paradigm is so hard and crucial to collectively design coherent complex systems. Most modeling paradigms are restricted to a single organisation. The dramatic consequence is that research is not reproducible unless models are translated from one paradigm to another. Unfortunately, behaviors are not invariant to model translation. This is why a system is so different from a program or a structure ; there is no notion of Turing completeness for an embodied sensorimotor system...

 

## Descriptive formalism

## Implementation framework

## Evaluation protocol


# Schedule

# Caveats & Shortcomings




