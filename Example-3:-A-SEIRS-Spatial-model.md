## The SEIRS spatial model
Consider the population is distributed over a set of patches (regions). The individuals from one patch can move to the neighbouring ones. 
Consider the number of individuals in each patch is Np. The ODE represent this concern is below:

![](https://lh4.googleusercontent.com/-WwfjGMtUAIg/VpjPjNfqLbI/AAAAAAAACLc/Jgd8CGYQb2c/w264-h68-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.19%2BPM.png)

Suppose a SEIRS model in which individuals are categorised in four classes: first, all newborn individuals are assumed to be in Susceptible (S) then enter in Exposed (E) class who are infected but not yet infectious, become Infectious (I) and then change to Recovery (R ). After a period, individuals will enter to the Susceptible class again.
The system of ODEs represents the SEIRS model is following:

![](https://lh5.googleusercontent.com/-pB5s0RUrgcw/VpjPmfr_iuI/AAAAAAAACLw/7isHfSkfiGE/w294-h176-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.26%2BPM.png)

This model can be specified through two concerns: spatial concern and SEIRS concern. In the next section, we specify this model using the core API syntax of the Kendrick language. The model using Kendrick DSL will be presented after.

## Definition of the spatial concern
Suppose that the population is distributed on 5 patches organised in a ring, patch i connects to patch i+1 and patch n connect to patch 1.

```smalltalk
    spatialConcern := KEConcern new.
	spatialConcern addAttribute: #patch value: (1 to: 5) asArray.
	spatialConcern addParameter: #rho.
	(1 to: 5) do: [ :i| 
		(i < 5) 
		ifTrue: [  
			spatialConcern 
				addTransitionFrom: { #patch->i } 
				to: { #patch->(i+1) } 
				probability: [ :aModel| aModel atParameter: #rho ].
		]
		ifFalse: [  
			spatialConcern 
				addTransitionFrom: { #patch->i } 
				to: { #patch->1 } 
				probability: [ :aModel| aModel atParameter: #rho ].
		]
	]. 
```

## Definition of the SEIRS concern
```smalltalk
 seirsConcern := KEConcern new.
    seirsConcern attributes: {#status->#(#S #E #I #R)}.
    seirsConcern addParameters: { #beta. #gamma. #mu. #sigma. #v }.
    seirsConcern addParameter: #lambda value: [ :aModel | 
            (aModel atParameter: #beta) * 
            (aModel atCompartment: {#status->#I}) / (aModel atParameter: #N) ].
    seirsConcern
        addTransitionFrom: '{#status: #S}'
        to: '{#status: #E}'
        probability: [ :aModel | 
            (aModel atParameter: #lambda) ].
    seirsConcern 
        addTransitionFrom: '{#status: #E}' 
        to: '{#status: #I}' 
        probability: [ :aModel | aModel atParameter: #sigma ].
    seirsConcern 
        addTransitionFrom: '{#status: #I}' 
        to: '{#status: #R}' 
        probability: [ :aModel | aModel atParameter: #gamma ].
    seirsConcern 
        addTransitionFrom: '{#status: #R}' 
        to: '{#status: #S}' 
        probability: [ :aModel | aModel atParameter: #v ].
    #(S E I R) do: [ :each| 
        seirsConcern 
            addTransitionFrom: {#status->each}
            to: #empty 
            probability: [ :aModel | aModel atParameter: #mu ].
        ].
    seirsConcern 
        addTransitionFrom: #empty 
        to: '{#status: #S}' 
        probability: [ :aModel | aModel atParameter: #mu ].
```

## Specification of the model
We will integrate two concerns defined above in the model and then specify interactions between these concerns. The full script of the model is:
```smalltalk
   spatialConcern := KEConcern new.
    spatialConcern addAttribute: #patch value: (1 to: 5) asArray.
    spatialConcern addParameter: #rho.
    (1 to: 5) do: [ :i| 
        (i < 5) 
        ifTrue: [  
            spatialConcern 
                addTransitionFrom: { #patch->i } 
                to: { #patch->(i+1) } 
                probability: [ :aModel| aModel atParameter: #rho ].
        ]
        ifFalse: [  
            spatialConcern 
                addTransitionFrom: { #patch->i } 
                to: { #patch->1 } 
                probability: [ :aModel| aModel atParameter: #rho ].
        ]
    ]. 

   seirsConcern := KEConcern new.
    seirsConcern attributes: {#status->#(#S #E #I #R)}.
    seirsConcern addParameters: { #beta. #gamma. #mu. #sigma. #v }.
    seirsConcern addParameter: #lambda value: [ :aModel | 
            (aModel atParameter: #beta) * 
            (aModel atCompartment: {#status->#I}) / (aModel atParameter: #N) ].
    seirsConcern
        addTransitionFrom: '{#status: #S}'
        to: '{#status: #E}'
        probability: [ :aModel | 
            (aModel atParameter: #lambda) ].
    seirsConcern 
        addTransitionFrom: '{#status: #E}' 
        to: '{#status: #I}' 
        probability: [ :aModel | aModel atParameter: #sigma ].
    seirsConcern 
        addTransitionFrom: '{#status: #I}' 
        to: '{#status: #R}' 
        probability: [ :aModel | aModel atParameter: #gamma ].
    seirsConcern 
        addTransitionFrom: '{#status: #R}' 
        to: '{#status: #S}' 
        probability: [ :aModel | aModel atParameter: #v ].
    #(S E I R) do: [ :each| 
        seirsConcern 
            addTransitionFrom: {#status->each}
            to: #empty 
            probability: [ :aModel | aModel atParameter: #mu ].
        ].
    seirsConcern 
        addTransitionFrom: #empty 
        to: '{#status: #S}' 
        probability: [ :aModel | aModel atParameter: #mu ].

        model := KEModel new.
    model population: (KEPopulation size: 5000).
    model integrate: spatialConcern.
    model integrate: seirsConcern.

   model atParameter: #beta assignValue: [ :aModel| |c val| 
        c := aModel currentCompartment at: #patch.
        c = 1 ifTrue: [ val := 0.75 ] ifFalse: [ val := 0.5 ].
        val 
    ].
    model atParameter: #v assignValue: 0.00274.
    model atParameter: #mu assignValue: 0.0000365.
    model atParameter: #sigma assignValue: 0.5.
    model atParameter: #gamma assignValue: 0.25.
    model atParameter: #N assignValue: [ :aModel| |c| 
        c := aModel currentCompartment at: #patch.
        aModel sizeOfPopulation: c
        ].
    model atParameter: #rho assignValue: 0.03. 
    model atParameter: #lambda assignValue: [ :aModel| |c|
        c := aModel currentCompartment at: #patch.
        (aModel atParameter: #beta) * (aModel atCompartment: {#status->#I. #patch->c}) / (aModel atParameter: #N)
    ].

   model atCompartment: { #status->#S. #patch->1 } put: 900 atOthersPut: 0.
    model atCompartment: { #status->#I. #patch->1 } put: 100.
    model atCompartment: { #status->#S. #patch->2 } put: 1000.
    model atCompartment: { #status->#S. #patch->3 } put: 1000.
    model atCompartment: { #status->#S. #patch->4 } put: 1000.
    model atCompartment: { #status->#S. #patch->5 } put: 1000.

   simulator := KESimulator new: #RungeKutta from: 0 to: 500 step: 1.
    simulator executeOn: model.
    db := KEDiagramBuilder new.
    db data: [|tmp| tmp := OrderedCollection new.
    tmp addAll: (simulator timeSeriesAt: '{#status: #I,#patch:1}').
    tmp addAll: (simulator timeSeriesAt: '{#status: #I,#patch:2}').
    tmp addAll: (simulator timeSeriesAt: '{#status: #I,#patch:3}').
    tmp addAll: (simulator timeSeriesAt: '{#status: #I,#patch:4}').
    tmp addAll: (simulator timeSeriesAt: '{#status: #I,#patch:5}').
    tmp] value.
    db legends: { 'patch 1'. 'patch 2'. 'patch 3'. 'patch 4'. 'patch 5'}.
    db legendTitle: 'Infectious'.
    db xLabel: 'Time (days)'.
    db open
```


![](images/example3.png)

## Specification of the spatial SEIRS model Kendrick DSL syntax:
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