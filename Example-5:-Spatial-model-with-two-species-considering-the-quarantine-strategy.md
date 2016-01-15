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