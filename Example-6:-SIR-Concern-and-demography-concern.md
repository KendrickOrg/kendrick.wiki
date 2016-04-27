We define the SIR demography model as the composition of two concerns: SIR Concern and demography concern in which the later depends on the first.
```smalltalk
|demogConcern sirConcern model simulator db|
sirConcern := KEConcern new.
sirConcern attributes: { #status->#(S I R) }.
sirConcern addParameters: { #beta. #gamma }.
sirConcern
	addTransitionFrom: '{#status: #S}'
	to: '{#status: #I}'
	probability: [ :aModel | 
		(aModel atParameter: #beta) * 
		(aModel atCompartment: {#status->#I}) ].
sirConcern 
	addTransitionFrom: '{#status: #I}' 
	to: '{#status: #R}' 
	probability: [ :aModel | aModel atParameter: #gamma ].
demogConcern := KEConcern dependOn: sirConcern.
demogConcern addParameter: #mu.
demogConcern 
	addTransitionFrom: { #status->#S } 
	to: #empty 
	probability: [ :aModel| aModel atParameter: #mu ].
demogConcern 
	addTransitionFrom: { #status->#I } 
	to: #empty 
	probability: [ :aModel| aModel atParameter: #mu ].
demogConcern 
	addTransitionFrom: { #status->#R } 
	to: #empty 
	probability: [ :aModel| aModel atParameter: #mu ].
demogConcern 
	addTransitionFrom: #empty 
	to: { #status->#S } 
	probability: [ :aModel| aModel atParameter: #mu ].

model := KEModel new population: (KEPopulation size: 5000).
model integrate: sirConcern.
model integrate: demogConcern.
model atCompartment: { #status->#S } put: 4975 atOthersPut: 0.
model atCompartment: { #status->#I } put: 25.
model atParameter: #beta assignValue: 1/5000.
model atParameter: #gamma assignValue: 1/10.
model atParameter: #mu assignValue: 5e-4 .
simulator := KESimulator new: #RungeKutta from: 0.0 to: 146 step: 0.1.
simulator executeOn: model.
db := KEDiagramBuilder new.
db data: (simulator timeSeriesAt: '{#status: #I}').
db open
```

![Dynamics obtained from applying RK4 Solver on this model](https://lh5.googleusercontent.com/-UQd2PKJNRB4/VyBo74AFV7I/AAAAAAAACUs/akHp578LncgHEcf7LyNtOFbWtG68IyoQQCL0B/w532-h351-no/example6.png)