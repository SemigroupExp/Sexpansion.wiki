# StructureConstantSet.java

Class to represent a Lie algebra, by mean of its structure constants.

## Class Constructors

### StructureConstantSet( int n )

Creates a StructureConstantSet for a Lie algebra of dimension n.

## Public Methods

### generatorsCommute( int i , int j )

Returns true if the generators commute.

### setStructureConstant( int a , int b , int c, double fabc )

Sets the value of f_{ab}^c to a given value (fabc). It sets f_{ab}^{c} and also f_{ba}^c.

### structureConstant( int a, int b , int c )

 Returns the value of f_{ab}^c

### show()

Shows the structure constants. It shows n boxes, so f_{ij}^k is shown in box i, row j, column k.

### cartanKillingMetric()

Calculates the Cartan-Killing metric of the Lie algebra

### adjointGenerators ()

Calculates the adjoint generators and returns a Matrix[] containing the adjoint generators.

### semisimpleAdjointGenerators ()

Calculates the semi simple adjoint Generators. Returns a Matrix[] containing the Semi Simple Adjoing Generators.

### semisimpleAdjointGeneratorsReferences ()

Returns a list with the number of semi simple generators. I.e, generators { 1 , 4 and 6 }.

### maximalAbelianSubalgebra ()

Returns a SetS object containing the maximal abelian subalgebra.

