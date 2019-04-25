```smalltalk
|model sirConcern ageConcern simulator db| 
model := KEModel new.

sirConcern := KEModelPart new.
sirConcern addAttribute: #status value: #(#S #I #R).
sirConcern addParameters: { #beta. #lambda. #gamma. #b. #mu }.
sirConcern 
	addTransitionFrom: '{#status: #S}' 
	to: '{#status: #I}' 
	probability: 'lambda'.
sirConcern 
	addTransitionFrom: '{#status: #I}' 
	to: '{#status: #R}' 
	probability: 'gamma'.
sirConcern
	addTransitionFrom: '{#status: #S}' 
	to: #empty 
	probability: 'mu'.
sirConcern
	addTransitionFrom: '{#status: #I}' 
	to: #empty 
	probability: 'mu'.	
sirConcern
	addTransitionFrom: '{#status: #R}' 
	to: #empty 
	probability: 'mu'.
sirConcern
	addTransitionFrom: #empty
	to: '{#status: #S}'
	probability: 'b'.

ageConcern := KEModelPart new.
ageConcern addAttribute: #age value: #(#J #A).
ageConcern addParameters: { #m }.
ageConcern 
	addTransitionFrom: '{#age: #J}' 
	to: '{#age: #A}' 
	probability: 'm'.

model integrate: sirConcern.
model integrate: ageConcern.
model population: (KEPopulation size: 100).
model addParameter: #beta0 value: 0.1.
model atParameter: #beta assignValue: 'beta0*sin(t)'.
model atParameter: #gamma assignValue: 1/30.
model atParameter: #m assignValue: 1/50.
model atParameter: #lambda assignValue: [ :aModel|
	((aModel atParameter: #beta)*
	(aModel atCompartment: '{#status:#I}')/
	(aModel atParameter: #N)) sum ].
model atParameter: #b assignValue: [ :aModel| 
	|c val|.
	c := aModel currentCompartment at: #age.
	c = #J ifTrue: [ val := 0.005 ].
	c = #A ifTrue: [ val := 0 ].
	val
	].
model atParameter: #mu assignValue: [ :aModel| 
	|c val|.
	c := aModel currentCompartment at: #age.
	c = #J ifTrue: [ val := 0.01 ].
	c = #A ifTrue: [ val := 0.0025 ].
	val
	].
model atCompartment: { #status->#S. #age->#A } put: 90.
model atCompartment: { #status->#I. #age->#A } put: 10.
simulator := KESimulator new: #Gillespie from: 0.0 to: 365 step: 1.
simulator executeOn: model.
db := KEDiagramBuilder new.
db data: simulator timeSeriesOutputs.
db open.
```

![Dynamics obtained from applying Gillespie Simulation on the model](https://i.ibb.co/GRscmwj/M2Vis.png)