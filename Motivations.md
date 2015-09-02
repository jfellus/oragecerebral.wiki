# Motivations 

Modeling, describing and coding complex autonomous robot behaviors is a non-trivial task that requires dedicated software.
Critical features include, but are not limited to : 

* Real-time data processing flow 
* Concurrent processes with synchronous/asynchronous data exchanges  
* Heterogeneous hardware architecture (controllers, CPU, GPU, FPGA, sensors, motors, ...) 
* Sensorimotor loops 
* Non-stationary learning 
* Multimodality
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

![the virtous loop](A.jpg)
For this reason, we (A.Blanchard & J.Fellus) believe that academic research and robotics industry should maintain a permanent innovation network, so that : 

1. Researchers propose novel models with strong theoretical foundations to the industry. This way, novelty is smoothly turned into innovative products and services.

2. Industrials stabilise and optimize the models, integrating the end-user's feedback. Together with the precious data collected from a real user world, the fine-tuned models can then be used by the researchers to assess the validity of desired behaviors, make finer theoretical predictions and can serve as stabilized tools to build new models from. 


## Four pillars

![the project's four pillars](pillars.jpg)

These are very general (and misty) motivations. Concretely, we claim that such a virtous loop can't be obtained without a *common software tool*.  By common software tool, we mean : 
* A common *modeling paradigm* through a Integrated Development Environment (IDE)
* A common *descriptive formalism* through a normalized Technical Documentation Repository (TDR), made of scientific articles, internal technical reports, but NOT code documentation. It should be handled by most people _interested in understanding what is going on, but not necessarily contributing to it_.
* A common *implementation framework* allowing anyone to contribute new functionnalities and create a whole system out of them in his favorite programming language. 
* A common *behavioral evaluation protocol* through a well-defined experimental methodology that suits both academic practices and industrial requirements.

We consider that current tools sharing this aim are not satisfactory. 

# Side motivations


##### An Open environment

We believe that such an design environment must be very easy to take in hand, even for an undergraduate student. Contributions from everyone should be valuable in some way, meaning that any volunteer should be able to contribute to the ecosystem from its limited knowledge scope (in, _e.g._, programming, system design, learning theory, signal processing). 

We thus think that its place is in the public domain, as a free and open-source software toolset.

Clearly, any environment satisfying all these constraints can be very useful for educationnal purposes (in classes, internships, self-teaching at home). 

##### Transparency

To favor opening, the design environment should meet the following requirements : 

* It must be very intuitive 
* Complexity levels must be naturally exposed progressively to the beginner. 
* It is only a *design* environment. Any knowledge, data or application built through it should be understandable by non-users. 
* Once synthesized, designed systems must be self-contained (*i.e.*, independent of the design environment). They only make use of 

This wiki is thus the place for preliminary discussion of a brand new software toolset respecting these motivations. 
Feel free to contribute to the debate !

