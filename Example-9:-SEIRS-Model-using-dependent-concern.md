## Specification of the SEIRS Model 
We specify the SEIRS Model by combining the SEIR Concern and the SEIRS Concern that extends SEIR one
```smalltalk
KendrickModel SampleModel
	population: 5000.
	
Concern SEIRConcern
	attribute: #(status -> S  E  I  R);
	parameters: #(beta lambda sigma gamma mu);
	lambda: #(beta*I/N);
	transitions: #(
		S -- lambda --> E.
		E -- sigma --> I.
		I -- gamma --> R.
		status -- mu --> Empty.
		Empty -- mu --> S.
	).

Composition SEIRModel
	model: 'SampleModel';
	concern: 'SEIRConcern';
	S: 4999;
	I: 1;
	others: 0;
	mu: 0.0000351;
	sigma: 0.125;
	gamma: 0.143;
	beta: 2.14.
	
Simulation SEIRRK rungeKutta
	for: 'SEIRModel';
	from: 0; 
	to: 365; 
	step: 1.
	
(Visualization SEIRDiagramViz diagram 
	for: 'SEIRRK';
	xLabel: 'Time (days)') open.
	
Concern SEIRSConcern
	extends: 'SEIRConcern';
	parameters: #(v);
	addTransition: #(R -- v --> S).
	
Composition SEIRSModel
	model: 'SEIRModel';
	concern: 'SEIRSConcern';
	S: 4999;
	I: 1;
	others: 0;
	v: 0.00274.
	
Simulation SEIRSRK rungeKutta
	for: 'SEIRSModel';
	from: 0; 
	to: 365; 
	step: 1.
	
(Visualization SEIRSDiagramViz diagram 
	for: 'SEIRSRK';
	xLabel: 'Time (days)') open.
	
```
