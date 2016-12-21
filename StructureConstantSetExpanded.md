# StructureConstantSetExpanded
A class to represent the Lie algebra resulting of performing a S-expansion. When performing an S-expansion, we define the generators
T_A \equiv T_{a,\alpha} = X_a \lambda_\alpha . The Lie bracket then is given by :
[ T_{a, \alpha} , T_{b,\beta} ]  = \lambda_{\alpha} \lambda_{\beta} f_{ab}^c T_c = K_{\alpha \beta}^\gamma \lambda_\gamma f_{ab}^c T_c = K_{\alpha \beta}^\gamma  f_{ab}^c T_{ c , \gamma} \equiv C_{(a, \alpha) (b , \beta)}^{(c, \gamma)} T_{c,\gamma}

## Class Constructors

### StructureConstantSetExpanded( int n , int m )

Creates an empty object, able to accommodate an expansion of a n-dimensional Lie algebra by a semigroup or order m.

### StructureConstantSetExpanded( double [][][][][][] data)

We use a 6-dimensional array to save the structure constants. This way, C_{(a, \alpha) (b, \beta)}^{(c,\gamma)} is represented by data[a][\alpha][b ][\beta][c][\gamma].

## Public Methods
### get( int a , int b , int c , int d , int e , int f )

Returns  C_{(a , b) (c,d)}^{(e,f)}

### set( int a , int b, int c , int d, int e, int f, double value )

Sets the value of C_{(a , b) (c,d)}^{(e,f)} to 'value'

### show()

Prints the Structure Constant to Screen.

### cartanKillingMetric()

Calculates the Cartan-Killing metric of this Lie algebra and returns it as a Matrix[].

### detKC()

Returns the eigenValues of the Cartan-Killing matrix as double[].

### eigenValues()

Returns the eigenValues of the Cartan-Killing matrix.

### eigenVectors()

Returns a Jama.Matrix object containing the eigenVectors of the Cartan-Killing metric