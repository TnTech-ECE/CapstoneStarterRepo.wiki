## Big Picture
Essentially, the signoff document will inform the faculty mentor of the complete expectations (specs) the team has for what the subsystem will do. A *buildable* schematic will be included. The design will have been relevantly analysed using principles of electrical engineering (or physics et al as appropriate) to show that the design should meet the expectations. A BOM will be included in the signoff which includes all components that will be used.

##### Reasons to not sign off

- if the specs are vague
- if the specs are incomplete in the opinion of the faculty member (the supervisor is the subject matter expert, so if they feel the specs are incomplete, they are)
  
- if the schematics are not appropriate (circuits require circuit diagrams of some variety, mechanical systems require 3d models, etc)
- if the schematics are not detailed enough to be buildable by a 3rd party
  
- if the analysis does not substantiate that all the specs will be met
- if the analysis fails to consider important aspects of the system (ie. a power bus which has been analyzed to ensure that it provides the appropriate current and voltage but the noise from switching power supplies and motors et al has not been analyzed to verify that it is within the specs set by the components connected to the power bus)
- if the analysis is inappropriate. ie. an analysis has been performed to substantiate that the specs are met, but the analysis was done incorrectly or the wrong analysis was used. 
  
- if specs are assumed to be met without clear analytical reasoning. (this happens often with evaluating the analog to digital conversion resolution or the sampling rate of sensors. students often know that sensors should sample at the nyquist rate, but they have difficulty knowing how to calculate the nyquist rate in more abstract scenarios. ie. if attempting to measure the acceleration experienced by a cyclist, what is the nyquist rate of the signal?)
  
- if the BOM is not given with all components and prices (sometimes students will choose inappropriate components. If you happen to see an inductor that costs $75 without a good reason, this should not be allowed.)

##### When to signoff
If a buildable schematic is submitted for a design with the complete specs clearly given and shown to be met based on clear and convincing analysis of the design. And, if the BOM looks appropriate. 

##### Other things to look for
A common mistake made by teams is to treat each individual component as a subsystem. However, this is not generally acceptable. There are cases where this can make sense but only if they have identified a single component that truly does provide all the responsibilities of a subsystem defined in their conceptual design.

Treating components as subsystems wastes the time of the faculty member and makes the analysis trivial.


##### What not to do
Do not attempt to make sure that the design will work. By requiring the students to analyze the designs and holding them to a high standard, the probability that the design will work is greatly improved. However, it is likely that the design will still not work. This is good. Students will learn even more by having some success and some failure. When they have analyzed something and expect it to work, they will develop a deeper understanding still by having to analyze why they were wrong. Further, it provides an opportunity for the students to improve the design (which is an important part of the engineering process). 

Faculty supervisors should provide a high level of critical input into the specification and analysis of a designed system, and to recommend improvements to the design. However, it is not the faculty members role or responsibility to ensure that the design will work. 

