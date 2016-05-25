As same as the model expressed in the Example 4. But in this example, we consider the quarantine strategy to restrict the travel of infectious individuals. 

## The SEIRS model with quarantine strategy
The SEIRS model with quarantine is formulated as below:
![](https://lh3.googleusercontent.com/-6tLAecxNftg/V0R9Xx2IAMI/AAAAAAAACXY/qKxhZnSQ0vs7g79MRgygoh9epDdnaCNbQCL0B/w365-h229-no/Screen%2BShot%2B2016-05-24%2Bat%2B11.07.51%2BPM.png)

Here, the quarantine concern will be specified as a dependent concern of the SEIR concern.
```smalltalk
        QuarantineConcern := KEConcern dependOn: SEIRConcern.
	QuarantineConcern addStatus: #(Q).
	QuarantineConcern addTransitionFrom: { #status->#I } to: { #status->#Q } probability: 'delta'.
	QuarantineConcern addTransitionFrom: { #status->#Q } to: { #status->#R } probability: 'epsilon'.
	QuarantineConcern addTransitionFrom: { #status->#Q } to: #empty probability: 'mu'.
	QuarantineConcern addParameters: { #delta. #epsilon }.
	QuarantineConcern addParameter: #lambda value: 'beta*I/(N-Q)'.
```


To do that, juste change the functional rate of the migration transitions (through the rate rho).

```smalltalk
model atParameter: #rho assignValue: [ :aModel| |c val|
		c := aModel currentCompartment at: #species.
		c = #bird ifTrue: [ val := 0.1 ].
		c = #human ifTrue: [ val := 0.03 ].
		c := aModel currentCompartment at: #status.
		c = #I ifTrue: [ val := 0 ].
		val
	].
```

## The spatial with two species model considering the quarantine strategy
We will reuse the definition of: SEIRS, spatial, multi-species concerns which are introduced in the Example 4.

## Comparing to the results of the Example 4
Because of the restriction of travel of infectious individuals, the total number of infectious in each species reduces.

![](https://lh4.googleusercontent.com/-ah9rLl0nQZQ/Vpja6rNuLgI/AAAAAAAACPY/RsO77TIqx_M/w550-h501-no/Screen%2BShot%2B2016-01-15%2Bat%2B6.41.09%2BPM.png)

The script that generates the result shown above:
```smalltalk
model := KEModel new population: (KEPopulation size: 27500).

"Multi-host concern"
multiHostConcern := KEConcern new.
multiHostConcern
   addAttribute: #species 
   value: #(#human #bird).

"Spatial concern"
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

"SEIRS concern"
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

"Concerns integration"

    model integrate: spatialConcern.
    model integrate: multiHostConcern.
    model integrate: seirsConcern.

    model atParameter: #beta assignValue: 1.
    model atParameter: #mu assignValue: [ :aModel| |c val| 
        c := aModel currentCompartment at: #species.
        c = #human ifTrue: [ val := 0.0000365 ].
        c = #bird ifTrue: [ val := 0.00137 ].
        val ].
    model atParameter: #sigma assignValue: [ :aModel| |c val| 
        c := aModel currentCompartment at: #species.
        c = #human ifTrue: [ val := 0.5 ].
        c = #bird ifTrue: [ val := 0.67 ].
        val ].
    model atParameter: #gamma assignValue: [ :aModel| |c val| 
        c := aModel currentCompartment at: #species.
        c = #human ifTrue: [ val := 0.25 ].
        c = #bird ifTrue: [ val := 0.233 ].
        val ].
    model atParameter: #v assignValue: 0.00274.
    model atParameter: #N assignValue: [ :aModel| |c| 
        c := OrderedCollection new.
        c add: (aModel currentCompartment at: #patch).
        c add: (aModel currentCompartment at: #species).
        aModel sizeOfPopulation: (c asArray)
    ].
    model atParameter: #rho assignValue: [ :aModel| |c val|
        c := aModel currentCompartment at: #species.
        c = #bird ifTrue: [ val := 0.1 ].
        c = #human ifTrue: [ val := 0.03 ].
        val
    ].
    model addParameter: #delta value: [ :aModel| |c val| 
        c := aModel currentCompartment at: #species.
        c = #human ifTrue: [ val := #(0 0.21) ].
        c = #bird ifTrue: [ val := #(0 0.42) ].
        val
    ]. 
    model atParameter: #lambda assignValue: [ :aModel| |c|
        c := aModel currentCompartment at: #patch.
        ((aModel atParameter: #beta) *
        (aModel atParameter: #delta) *
        (aModel atCompartment: {#status->#I. #patch->c}) / (aModel atParameter: #N)) sum.
    ].
    model 
        atCompartment: { #status->#S. #species->#bird. #patch->1 } 
        put: 4990
        atOthersPut: 0.
    model 
        atCompartment: { #status->#I. #species->#bird. #patch->1 } 
        put: 10.
    2 to: 5 do: [ :i| 
        model 
            atCompartment: { #status->#S. #species->#bird. #patch->i } 
            put: 5000.
    ].
    1 to: 5 do: [ :i| 
        model 
            atCompartment: { #status->#S. #species->#human. #patch->i } 
            put: 500 
    ].

    simulator := KESimulator new: #RungeKutta from: 0 to: 500 step: 1.
	simulator executeOn: model.
	db := KEDiagramBuilder new.
	data := OrderedCollection new.
	f := [:name| |d tmp|
		tmp := (simulator timeSeriesAt: name) collect: [ :e| e value ].
		d := OrderedCollection new.
		1 to: tmp first data size do: [ :k| d add: (tmp collect: [:e| e data at: k]) sum ].
		(KETimeSeries from: d withIndex: tmp first index) compartment: (STON fromString: name)
		].
	data addAll: { 
		(f value: '{#status:#I, #species:#bird}'). 
		(f value: '{#status:#I, #species: #human}') }.
	
	model resetCompartments.
	model atParameter: #rho assignValue: [ :aModel| |c val|
		c := aModel currentCompartment at: #species.
		c = #bird ifTrue: [ val := 0.1 ].
		c = #human ifTrue: [ val := 0.03 ].
		c := aModel currentCompartment at: #status.
		c = #I ifTrue: [ val := 0 ].
		val
	].
	simulator := KESimulator new: #RungeKutta from: 0 to: 500 step: 1.
	simulator executeOn: model.
	data addAll: { 
		(f value: '{#status:#I, #species:#bird}'). 
		(f value: '{#status:#I, #species: #human}') }.
	db data: data.		
	db xLabel: 'Time (days)'.
	db legendTitle: 'Total of infectious'.
	db legends: { 'birds'. 'humans'. 'birds with quarantine'. 'humans with quarantine' }.

	db open	
```