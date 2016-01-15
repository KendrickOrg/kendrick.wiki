## The SEIRS spatial model with two species
As same as the model expressed in the Example 4. But in this example, we consider the quarantine strategy to restrict the travel of infectious individuals. To do that, juste change the functional rate of the migration transitions (through the rate rho).

<pre><code>
model atParameter: #rho assignValue: [ :aModel| |c val|
		c := aModel currentCompartment at: #species.
		c = #bird ifTrue: [ val := 0.1 ].
		c = #human ifTrue: [ val := 0.03 ].
		c := aModel currentCompartment at: #status.
		c = #I ifTrue: [ val := 0 ].
		val
	].
</code></pre>

## Comparing to the results of the Example 4
Because of the restriction of travel of infectious individuals, the total number of infectious in each species reduces.

![](https://lh4.googleusercontent.com/-ah9rLl0nQZQ/Vpja6rNuLgI/AAAAAAAACPY/RsO77TIqx_M/w550-h501-no/Screen%2BShot%2B2016-01-15%2Bat%2B6.41.09%2BPM.png)

The script that generates the result shown above:
<pre><code>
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
</code></pre>