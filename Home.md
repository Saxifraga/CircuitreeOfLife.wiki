CircuitreeOfLife is the repository for my E90 senior design project code. The goal is to create a genetic algorithm that will automatically generate circuits to spec. 

Ngspice (http://ngspice.sourceforge.net/), an open-source circuit simulator based on the commonly-used SPICE, is the basis of this project. My Python code randomly generates circuit netlists that can be interpreted by Ngspice, then uses the principle of evolutionary programming to cull, reproduce, and mutate the solutions. In the end, the fittest solution should closely fit the specifications. 

So far, I have mostly explored frequency response