## The SEIR with demographic model
The most appropriate model representing measles epidemics is the SEIR with demography model in which individuals are categorised in for classes: first, all the newborn individuals are assumed in Susceptible (S), then enter in Exposed (E) class who are infected but not yet infectious, become Infectious (I) and finally change to Recovery R. The system of ODEs represents this model is following:

![ODE system of Measles model](http://mathurl.com/hfgnsdl.png)

## Kendrick script to specify this model
```smalltalk
ModelComponent	Measles
	attribute: #(status -> S E I R);
	parameters: #(beta gamma mu sigma); 
	equations: #(
	   S:t=mu*N - beta*S*I - mu*S.
           E:t=beta*S*I - sigma*E - mu*E.
           I:t=sigma*E - gamma*I - mu*I.
           R:t=gamma*I - mu*R.
	);
	population: 100000;
	S: 99999;
	I: 1;
	others: 0;
	beta: 0.0000214;
	gamma: 0.143;
	mu: 0.0000351;
	sigma: 0.125.	
		
Simulation MeaslesRKSim rungeKutta
	forModel: 'Measles';
	from: 0.0; 
	to: 150; 
	step: 1.
	
Visualization MeaslesDiagramViz diagram 
	for: 'MeaslesRKSim';
	xLabel: 'Time';
	view
```

![Dynamics obtained from applying RK4 Solver on the measles model](images/example1.png)