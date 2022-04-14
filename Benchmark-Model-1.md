```Smalltalk
   model := KEModel new.
    model attributes: 
        {#status->#(#S #I #R)}.
    
    model
        addTransitionFrom: {#status -> #S}
        to: {#status -> #I}
        probability: [ :m | 
            (m atParameter: #beta) * 
            (m atCompartment: {#status->#I}) / 
            (m atParameter: #N) ].
    model addTransitionFrom:  {#status -> #I}
            to: {#status -> #R} 
            probability: [ :m | m atParameter: #gamma ].
            
    model atCompartment: { #status->#S } put: 90.
    model atCompartment: { #status->#I } put: 10.
    model atCompartment: { #status->#R } put: 0.
    
    model atParameter: #beta assignValue: 0.1.
    model atParameter: #gamma assignValue: 1/30.
    model atParameter: #N assignValue: 100.
    
    simulator := KESimulator
        new: #Gillespie
        from: 0.0
        to: 365
        step: 1.
    simulator executeOn: model.
    chart := KEChart new 
        addDataFrame: (simulator timeSeriesOutputsAt: {(#status -> #S)});         addDataFrame: (simulator timeSeriesOutputsAt: {(#status -> #I)});         addDataFrame: (simulator timeSeriesOutputsAt: {(#status -> #R)}).
    chart xLabel: 'Time (year)'.
    chart plot
```

```Smalltalk
KModel SIR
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
        open.
```

<img width="805" alt="Screenshot 2019-04-25 at 11 41 41" src="https://user-images.githubusercontent.com/327334/56734134-f6178e80-6759-11e9-8a96-524bf720f949.png">
<img width="807" alt="Screenshot 2019-04-25 at 11 19 22" src="https://user-images.githubusercontent.com/327334/56734141-f9ab1580-6759-11e9-8b8c-0ec6688f3f42.png">
