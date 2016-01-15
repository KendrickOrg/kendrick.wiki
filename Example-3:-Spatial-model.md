## The SEIRS spatial model
Consider the population is distributed over a set of patches (regions). The individuals from one patch can move to the neighbouring ones. 
Consider the number of individuals in each patch is Np. The ODE represent this concern is below:

![](https://lh4.googleusercontent.com/-WwfjGMtUAIg/VpjPjNfqLbI/AAAAAAAACLc/Jgd8CGYQb2c/w264-h68-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.19%2BPM.png)

Suppose a SEIRS model in which individuals are categorised in four classes: first, all newborn individuals are assumed to be in Susceptible (S) then enter in Exposed (E) class who are infected but not yet infectious, become Infectious (I) and then change to Recovery (R ). After a period, individuals will enter to the Susceptible class again.
The system of ODEs represents the SEIRS model is following:

![](https://lh5.googleusercontent.com/-pB5s0RUrgcw/VpjPmfr_iuI/AAAAAAAACLw/7isHfSkfiGE/w294-h176-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.26%2BPM.png)

This model can be specified through two concerns: spatial concern and SEIRS concern

## Definition of the spatial concern
Suppose that the population is distributed on 5 patches organised in a ring, patch i connects to patch i+1 and patch n connect to patch 1.

<pre><code>
| spatialConcern|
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
</pre></code>

## Definition of the SEIRS concern
<pre><code>
| SEIRSConcern |
	SEIRSConcern := KEConcern new.
	SEIRSConcern attributes: {#status->#(#S #E #I #R)}.
	SEIRSConcern addParameters: { #beta. #gamma. #mu. #sigma. #v }.
	SEIRSConcern addParameter: #lambda value: [ :aModel | 
			(aModel atParameter: #beta) * 
			(aModel atCompartment: {#status->#I}) / (aModel atParameter: #N) ].
	SEIRSConcern
		addTransitionFrom: '{#status: #S}'
		to: '{#status: #E}'
		probability: [ :aModel | 
			(aModel atParameter: #lambda) ].
	SEIRSConcern 
		addTransitionFrom: '{#status: #E}' 
		to: '{#status: #I}' 
		probability: [ :aModel | aModel atParameter: #sigma ].
	SEIRSConcern 
		addTransitionFrom: '{#status: #I}' 
		to: '{#status: #R}' 
		probability: [ :aModel | aModel atParameter: #gamma ].
	SEIRSConcern 
		addTransitionFrom: '{#status: #R}' 
		to: '{#status: #S}' 
		probability: [ :aModel | aModel atParameter: #v ].
	#(S E I R) do: [ :each| 
		SEIRSConcern 
			addTransitionFrom: {#status->each}
			to: #empty 
			probability: [ :aModel | aModel atParameter: #mu ].
		].
	SEIRSConcern 
		addTransitionFrom: #empty 
		to: '{#status: #S}' 
		probability: [ :aModel | aModel atParameter: #mu ].
</pre></code>