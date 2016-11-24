# Selector.java
A Java Class to represent a selector. A selector is defined with the equality \lambda_\alpha \lambda_\beta = K_{\alpha \beta}^\gamma \lambda_\gamma. Its use is very convenient to describe S-expansions. The components of a selector can only take the values 0 or 1.
## Class Constructors
### Selector ( int n )
Constructs a selector for a semigroup of order n.
## Class Methods
## set( int a , int b , int c , int valor )
Sets the value of the K_{ab}^c component of the selector to valor.
## get( int a, int b, int c)
Returns the value of the K_{ab}^c component of the selector.
## selectorMetric()
Computes and return the "metric" matrix wich results of the contraction of the Selector.
## show()
Prints the selector to screen in a fancy way. It shows n boxes of dimension nxn, so the component K_{ab}^c is found in box a, row b, column c.
## expandedMetric( Matrix metrica )
Computes the metric matrix of an S-expanded Lie algebra, given the metric of the original algebra.


