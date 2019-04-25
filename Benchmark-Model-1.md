```smalltalk
KendrickModel SIR
	attribute: #(status -> S I R);
	parameters: #(beta lambda gamma);
	transitions: #(
		S -- lambda --> I.
		I -- gamma --> R.
	);
	lambda: #(beta*I/N).
	
Composition Model1
	model: 'SIR'.
	
Scenario M1Parameters
	 on: 'Model1';
	 populationSize: 100;
    beta: 0.1; 
    gamma: 1/30; 
	 S: 90;
	 I: 10;
	 others: 0.
	
Simulation M1Sim gillespie
	scenarios: #(M1Parameters);
	from: 0.0; 
	to: 365; 
	step: 1.
	
Visualization MeaslesDiagramViz diagram 
	for: 'M1Sim';
	xLabel: 'Time (days)';
	exportToPng.
```