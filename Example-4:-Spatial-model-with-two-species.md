## The SEIRS spatial model with two species
As same as the Example 3, but we suppose the population consists of two species human and bird. The system of ODEs that represents the whole model after being integrated with three concerns: SEIRS, multi-species and spatial concerns.

![](https://lh5.googleusercontent.com/-YqH6jTyZ71k/VpjTF4yWgmI/AAAAAAAACNw/qE0OHyNXV-w/w427-h275-no/Screen%2BShot%2B2016-01-15%2Bat%2B6.07.47%2BPM.png)

## The SEIRS concern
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
</code></pre>
## The multi-species concern
<pre><code>
| multiHostConcern |
	multiHostConcern := KEConcern new.
	multiHostConcern 
		addAttribute: #species 
		value: #(#human #bird).
</code></pre>
## The spatial concern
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
</code></pre>
## The model integrated with three concerns:

## The deterministic dynamics of the total infectious for each species, resulting from the RK4 solver
