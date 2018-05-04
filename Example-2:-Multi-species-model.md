## A mosquito-borne disease with three host species
The SIR model with demography of a mosquito-borne disease with three host species: the primary host (mosquito) and two unspecified species, reservoir1, reservoir2.
The population is partitioned using two attributes: status and species leading to 3x3 compartments.
The system of ODEs representing this model is:

![The system of ODEs of SI multi-species model](https://lh5.googleusercontent.com/-5h-MaOFjL1k/VpjIAHEjhyI/AAAAAAAACJk/7ZN_u0FavUM/w291-h140-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.20.25%2BPM.png)

## The SIR model with three species written in Kendrick language
In this script, we define directly the transitions of the model. There are 6 transitions.
```smalltalk
KendrickModel SIR
	attribute: #(status -> S I R);
	parameters: #(beta lambda gamma mu);
	transitions: #(
		S -- lambda --> I.
		I -- gamma --> R.
		status -- mu --> Empty.
		Empty -- mu --> S.
	).	

KendrickModel Species
	parameters: #(rho);
	attribute: #(species -> mosquito reservoir1 reservoir2).
		
Composition Mosquito
	model: 'SIR';
	model: 'Species'.
	
Scenario MosquitoPopulation
	on: 'Mosquito';
	populationSize: 13000;
	S_species: #(9999 1000 2000);
	I_species: #(1 0 0).

Scenario MosquitoParameters
	on: 'Mosquito';
	gamma: 52;
	beta: 1;
	mu_species: #(12.17 0.05 0.05);
	rho_species: #(
		#(0 0.02 0.02) 
		#(0.02 0 0) 
		#(0.02 0 0)
	);	
	N: #(species);	
	lambda: #(beta*rho*I sum).

	
Simulation MosquitoGillepsie gillespie
    scenarios: #(MosquitoPopulation MosquitoParameters);
	from: 0.0; 
	to: 0.5; 
	step: 0.0027.
	
Visualization MosquitoDiagramViz diagram 
	for: 'MosquitoGillepsie';
	data: #(I sqrt);
	xLabel: 'Time (days)';
	exportToPng.
```

![Stochastic dynamics of infectious individuals from three host species resulting from using Gillespie's direct method](images/example2.png)