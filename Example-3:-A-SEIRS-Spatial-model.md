## The SEIRS spatial model
Consider the population is distributed over a set of patches (regions). The individuals from one patch can move to the neighbouring ones. 
Consider the number of individuals in each patch is Np. The ODE represent this concern is below:

![](https://lh4.googleusercontent.com/-WwfjGMtUAIg/VpjPjNfqLbI/AAAAAAAACLc/Jgd8CGYQb2c/w264-h68-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.19%2BPM.png)

Suppose a SEIRS model in which individuals are categorised in four classes: first, all newborn individuals are assumed to be in Susceptible (S) then enter in Exposed (E) class who are infected but not yet infectious, become Infectious (I) and then change to Recovery (R ). After a period, individuals will enter to the Susceptible class again.
The system of ODEs represents the SEIRS model is following:

![](https://lh5.googleusercontent.com/-pB5s0RUrgcw/VpjPmfr_iuI/AAAAAAAACLw/7isHfSkfiGE/w294-h176-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.26%2BPM.png)

This model can be specified through two concerns: spatial concern and SEIRS concern. In the next section, we specify this model using the core API syntax of the Kendrick language. The model using Kendrick DSL will be presented after.

```smalltalk
KendrickModel SIR
	attribute: #(status -> S I R);
	parameters: #(beta lambda gamma mu);
	transitions: #(
		S -- lambda --> I.
		I -- gamma --> R.
		status -- mu --> Empty.
		Empty -- mu --> S.).

KendrickModel SEIRS
	extends: 'SIR';
	parameters: #(sigma nu);
	delay: #(sigma , S -- lambda --> I  , E);
	addTransition:	#(R -- nu --> S.);
	addTransition: #(E -- mu --> Empty.).

KendrickModel Spatial1
	attribute: #(patch -> 1  2  3  4  5);
	parameters: #(rho);
	transitions: #(
		1 -- rho --> 2.
		2 -- rho --> 3.
		3 -- rho --> 4.
		4 -- rho --> 5.
		5 -- rho --> 1.).

Composition SEIRSpatial
	model: 'Spatial1';
	model: 'SEIRS'.

Scenario SEIRSpatialPopulation
	on: 'SEIRSpatial';
	populationSize: 5000;
	S_patch: #(900 1000 1000 1000 1000);
	I_patch: #(100 0 0 0 0).

Scenario SEIRSpatialParameters
	on: 'SEIRSpatial';
        beta_patch: #(0.75 0.5 0.5 0.5 0.5);
	N: #(patch);
	lambda: #(beta*I_patch/N);
	mu: 0.0000365;
	sigma: 0.5;
	gamma: 0.25;
	rho: 0.03;
	nu: 0.00274.
	
Simulation SEIRSSpatialRK rungeKutta
	scenarios: #(SEIRSpatialPopulation SEIRSpatialParameters);
	from: 0; 
	to: 500; 
	step: 1.
	
Visualization SEIRSSpatialViz diagram 
	for: 'SEIRSSpatialRK';
	data: #(I_patch);
	legends: #('patch 1' 'patch 2' 'patch 3' 'patch 4' 'patch 5');
	legendTitle: 'Infectious';
	xLabel: 'Time (days)';
        exportToPng.
```




![](images/example3.png)
