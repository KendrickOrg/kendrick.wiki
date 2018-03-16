As Kendrick is an embedded DSL for epidemiology, its syntax is based on the host-language: Smalltalk. The following sugar syntactic is used to define Kendrick models:

1. Define Kendrick concern:
```smalltalk
KendrickModel SIR
   attribute: #(status -> S I R);
   parameters: #(beta lambda gamma mu);
   transitions: #(
        S -- lambda --> I.
        I -- gamma --> R.
        status -- mu --> Empty.
        Empty -- mu --> S.).
```
It is also possible to using equation-based syntax to define Kendrick concern
```smalltalk
KendrickModel SIR
   attribute: #(status -> S I R);
   parameters: #(beta lambda gamma mu);
   equations: #(
        S:t = mu*N - beta*S*I - mu*S -- lambda --> I.
        I:t = beta*S*I - gamma*I - mu*I.
        R:t = gamma*I - mu*R.).
```
A concern may contains no transitions or params, like:
```smalltalk
KendrickModel TwoSpecies
   attribute: #(species -> human bird).
```
2. Combining concerns to create new a concern/model
```smalltalk
Composition SIRTwoSpecies
   model: 'SIRTwoSpecies';
   concern: 'SIR';
   concern: 'TwoSpecies'.
``` 
