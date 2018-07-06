## The SEIRS spatial model with two species
As same as the Example 3, but we suppose the population consists of two species human and bird. The system of ODEs that represents the whole model after being integrated with three concerns: SEIRS, multi-species and spatial concerns.

![](https://lh5.googleusercontent.com/-YqH6jTyZ71k/VpjTF4yWgmI/AAAAAAAACNw/qE0OHyNXV-w/w427-h275-no/Screen%2BShot%2B2016-01-15%2Bat%2B6.07.47%2BPM.png)

## Kendrick Script

```smalltalk
KendrickModel SEIRS
    attribute: #(status -> S E I R);
    parameters: #(beta lambda gamma mu sigma nu);
    lambda: #(beta*I/N);
    transitions: #(
        S -- lambda --> E.
        E -- sigma --> I.
        I -- gamma --> R.
        R -- nu --> S.
        status -- mu --> Empty.
        Empty -- mu --> S.).

KendrickModel MultiSpecies
    attribute: #(species -> human bird).

Map IndoChina
    for: #(country -> Thailand Laos Vietnam Cambodia MyanmarBurma);
    borders: #(
         #(0 1 0 1 1)
         #(1 0 1 1 1)
         #(0 1 0 1 0)
         #(1 1 1 0 0)
         #(1 1 0 0 0)
    ).

KendrickModel Spatial
    maps: 'IndoChina';
    withTransitionRate: #(rho).

Composition Influenza
    model: 'SEIRS';
    model: 'MultiSpecies';
    model: 'Spatial'.

Scenario Scr1
    on: 'Influenza';
    populationSize: 27500;
    mu_species: #(0.000365 0.00137);
    beta_species: #(
        #(0 0.21) 
        #(0 0.42));
    gamma_species: #(0.25 0.233);
    sigma_species: #(0.5 0.67);
    nu: 0.00274;
    rho_species: #(0.03 0.1);
    lambda: #(beta*I_patch/N sum);
    N: #(patch_species);
    S_species_patch: #(
        #(500 500 500 500 500) 
        #(4990 5000 5000 5000 5000));
    I_species_patch: #(
        #(0 0 0 0 0) 
        #(10 0 0 0 0)).

Simulation InfluenzaSim rungeKutta
    scenario: 'Scr1';
    from: 0;
    to: 500;
    step: 1.

Visualization InfluenzaViz diagram
    for: 'InfluenzaSim';
    data: #(I_species);
    legendTitle: 'Infectious';
    legends: #('humans' 'birds');
    xLabel: 'Time (days)';
    exportToPng.

Visualization InfluenzaViz2 map
    for: 'InfluenzaSim';
    data: #(country I_bird_country peakOfEpidemic).
```

![](https://lh6.googleusercontent.com/-nDfkCGxfTCU/VpjUnF9lKcI/AAAAAAAACOM/U4SoaQTkBvk/w622-h501-no/Screen%2BShot%2B2016-01-07%2Bat%2B7.35.35%2BPM.png)