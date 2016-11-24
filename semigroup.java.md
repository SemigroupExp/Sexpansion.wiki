# Semigroup.java

Semigroup.java is a class to represent discrete semigroups. 

## Class Constructors

### Semigroup(int [][]data)
Constructs a Semigroup from a 2D Array, the convention is to label the semigroup elements 1,2,3,...n and the 2D Array represents the multiplication table.
### Semigroup ( int order)
Constructs a Semigroup where the only element is the order of the semigroup.
## Class Methods
### toElegantReport()
Returns the multiplication table as a String.
### elements()
Returns the order of the semigroup.
### show()
Prints the multiplication table to console.
### isAssociative()
Returns true if the semigroup is Associative.
### isCommutative()
Returns True if the semigroup is Commutative.
### findZero()
Returns the zero element of the Semigroup, returns -1 if the semigroup has no zero element.
### loadFromFile( String Fname )
Loads all the multiplication tables from the sem.x files provided with the library.
### isResonant( SetS s0 , SetS s1)
Checks if a decomposition of a semigroup is resonant.
### findResonances( int n1, int n2 )
Finds a list of possible resonances with n1 elements in S0 and n2 elements in S1, returns a 2D array of SetS with format {SetS S0, SetS S1}.
### findAllResonances()
Finds all possible resonances, returns a 2D array of SetS with format {SetS S0, SetS S1}.
### permuteWith( SetS s )
Applies an isomorphism s to the semigroup.
### permute()
Returns a list of all the semigroups that are isomorphic to the given one.

