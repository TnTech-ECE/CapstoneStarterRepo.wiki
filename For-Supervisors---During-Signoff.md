## Big Picture
Essentially, the signoff document will inform the faculty supervisor of the complete expectations (specs and constraints) the team has for what the subsystem will do. A *buildable* schematic will be included. The design will have been relevantly analysed using principles of electrical engineering (or physics et al as appropriate) to show that the design should meet the expectations. A BOM will be included in the signoff which includes all components that will be used.

## Mindset

The supervisor represents technical expertise and engineering experience. In industry, funds aren't released until a process is completed to ensure the risk to company assets is quite low. This process typically involves having technical and stakeholder oversight before funds are released for purchasing. 

The team members are attempting to convince their supervisor (through appropriate application of analytical methods) that the design will work. 

### Reasons to not sign off

- if the specs/constraints are vague
- if the specs/constraints are incomplete in the opinion of the faculty member (the supervisor is the subject matter expert, so if they feel the specs are incomplete, they are)
  
- if the schematics are not appropriate (circuits require circuit diagrams of some variety, mechanical systems require 3d models, etc)
- if the schematics are not detailed enough to be buildable by a 3rd party
  
- if the analysis does not substantiate that all the specs will be met/constraints will not be violated
- if the analysis fails to consider important aspects of the system 
   - ie. a power bus which has been analyzed to ensure that it provides the appropriate current and voltage but the ripple from switching power supplies and motors et al has not been analyzed to verify that it is within the specs set by the components connected to the power bus
- if the analysis is inappropriate because the analysis was done incorrectly or the wrong analysis was used. 
  
- if specs/constraints are assumed to be met without clear analytical reasoning. (this happens often with evaluating the analog to digital conversion resolution or the sampling rate of sensors. students often know that sensors should sample at the nyquist rate, but they have difficulty knowing how to calculate the nyquist rate in more abstract scenarios. ie. if attempting to measure the acceleration experienced by a cyclist, what is the nyquist rate of the signal?)
  
- if the BOM is not given with all components and prices (sometimes students will choose inappropriate components. If you happen to see an inductor that costs $75 without a good reason, this should not be allowed.)

### Common Analysis Expectations

The following analysis expectations are considered "common". Please be sure to impose these to ensure a similar experience is had by all students.

- All sensing 
   - must be analyzed to ensure that the signal can be sampled by the system at or above the **Nyquist rate**.
   - must be analyzed to ensure amplitude will be appropriate.
- All power busses must be analyzed for **current, voltage, and ripple**. 
   - Often spice simulation is the best method.
   - The spice simulation needs to include the entire power circuit relevantly.
   - It is acceptable to replace components like the microcontroller by a block which takes the same voltage as input and consumes the same current as that listed in the datasheet for the MC. 
   - Switching power converters must be implemented fully in the simulation (as opposed to be replaced by idealized blocks).
- Unless stakeholders require it, designs should not use separate batteries/power supplies as a noise mitigation method.
   - This is a common method to avoid noise in the power bus from motors.
   - Motors are often attached to one battery with the other components attached to a separate battery.
   - This is a hack that works but is not typically an ideal design. 
   - Learning to anticipate, analyze, and mitigate noise in the power circuit is a great skill. 

## When to signoff
If a buildable schematic is submitted for a design with the complete specs clearly given and shown to be met based on clear and convincing analysis of the design. And, if the BOM looks appropriate. 

## Other things to look for
A common mistake made by teams is to treat each individual component as a subsystem. However, this is not generally acceptable. There are cases where this can make sense but only if they have identified a single component that truly does provide all the responsibilities of a subsystem defined in their conceptual design.

Treating components as subsystems wastes the time of the faculty member and makes the analysis trivial.


## What not to do
Do not attempt to make sure that the design will work. By requiring the students to analyze the designs and holding them to a high standard, the probability that the design will work is greatly improved. However, it is likely that the design will still not work. This is good. Students will learn even more by having some success and some failure. When they have analyzed something and expect it to work, they will develop a deeper understanding still by having to analyze why they were wrong. Further, it provides an opportunity for the students to improve the design (which is an important part of the engineering process). 

Faculty supervisors should provide a high level of critical input into the specification and analysis of a designed system, and to recommend improvements to the design. However, it is not the faculty members role or responsibility to ensure that the design will work. 

