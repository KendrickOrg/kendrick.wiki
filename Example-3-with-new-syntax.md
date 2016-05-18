## Specification of the spatial SEIRS model in new syntax
```smalltalk
KendrickModel SEIR
	population: 5000;
	attribute: #(status -> S  E  I  R);
	parameters: #(beta lambda sigma gamma mu v);
	lambda: #(beta*I/N);
	transitions: #(
		S -- lambda --> E.
		E -- sigma --> I.
		I -- gamma --> R.
		R -- v --> S.
		status -- mu --> Empty.
		Empty -- mu --> S.
	);
	S: 4999;
	I: 1;
	others: 0;
	v: 0;
	mu: 0.0000351;
	sigma: 0.125;
	gamma: 0.143;
	beta: 2.14.
	
Simulation SEIRRKSim rungeKutta
	forModel: 'SEIR';
	from: 0; 
	to: 365; 
	step: 1.
	
(Visualization SIRDiagramViz diagram 
	for: 'SEIRRKSim';
	xLabel: 'Time (days)') open.
	
Concern Spatial
	attribute: #(patch -> 1  2  3  4  5);
	parameters: #(rho);
	rho: 0.03;
	transitions: #(
		1 -- rho --> 2.
		2 -- rho --> 3.
		3 -- rho --> 4.
		4 -- rho --> 5.
		5 -- rho --> 1.
	).
	
Composition OneSpatialCombo
	model: 'SEIR';
	concern: 'Spatial';
	beta_patch: #(0.75 0.5 0.5 0.5 0.5);
	N: #(patch);
	lambda: #(beta*I_patch/N);
	v: 0.00274;
	mu: 0.0000365;
	sigma: 0.5;
	gamma: 0.25; 
	S_patch: #(900 1000 1000 1000 1000);
	I_patch: #(100 0 0 0 0).
	
Simulation SpatialRungeKutta rungeKutta
	for: 'OneSpatialCombo';
	from: 0; 
	to: 500; 
	step: 1.
	
(Visualization SpatialDiagramViz diagram 
	for: 'SpatialRungeKutta';
	data: #(I_patch);
	legends: #('patch 1' 'patch 2' 'patch 3' 'patch 4' 'patch 5');
	legendTitle: 'Infectious';
	xLabel: 'Time (days)') open.
```
