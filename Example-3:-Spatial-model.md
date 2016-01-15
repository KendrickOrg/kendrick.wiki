## The SEIRS spatial model
Consider the population is distributed over a set of patches (regions). The individuals from one patch can move to the neighbouring ones. 
Consider the number of individuals in each patch is Np. The ODE represent this concern is below:

![](https://lh4.googleusercontent.com/-WwfjGMtUAIg/VpjPjNfqLbI/AAAAAAAACLc/Jgd8CGYQb2c/w264-h68-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.19%2BPM.png)

Suppose a SEIRS model in which individuals are categorised in four classes: first, all newborn individuals are assumed to be in Susceptible (S) then enter in Exposed (E) class who are infected but not yet infectious, become Infectious (I) and then change to Recovery (R ). After a period, individuals will enter to the Susceptible class again.
The system of ODEs represents the SEIRS model is following:

![](https://lh5.googleusercontent.com/-pB5s0RUrgcw/VpjPmfr_iuI/AAAAAAAACLw/7isHfSkfiGE/w294-h176-no/Screen%2BShot%2B2016-01-15%2Bat%2B5.52.26%2BPM.png)