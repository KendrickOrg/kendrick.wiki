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

<img width="805" alt="Screenshot 2019-04-25 at 11 41 41" src="https://user-images.githubusercontent.com/327334/56734134-f6178e80-6759-11e9-8a96-524bf720f949.png">
<img width="807" alt="Screenshot 2019-04-25 at 11 19 22" src="https://user-images.githubusercontent.com/327334/56734141-f9ab1580-6759-11e9-8b8c-0ec6688f3f42.png">
