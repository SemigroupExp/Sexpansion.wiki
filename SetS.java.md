# SetS.java
A class to represent a set of integers, where none of them is repeated.
## Class Constructors
### SetS( int [] elements )
Builds a SetS from an array of integers.
### SetS( int n )
Builds a SetS of n elements, 1,2,3...n.
## Class Methods
### toElegantReport()
Returns the SetS as a String.
### show()
Prints the SetS to Screen in a fancy way.
### SetS eraseElement( int el)
Erases an element from a SetS
### addElement( int el )
Adds an element to the SetS.
### elementAt( int i )
Returns the ieth element of the SetS.
### setElement( int i , int value)
Gives the value "value" to the ieth element of the SetS.
### equalTo( SetS s )
Returns True if two sets are equal.
### find( int n )
Searches for an element in a SetS. Returns true if found.
### fillTheSpace( SetS s1 , SetS s2 , int orden)
Checks if, combining the elements in s1 and s2, we get all the elements from 1 up to orden
### cleanDuplicates( SetS [] lst)
Given a list of SetS objects, this method removes the duplicated sets.
### SetS sort(SetS s)
A SetS object is expected to have its elements ordered. This method orders it, in case it wasn't already ordered.
### subSets( int n )
Returns all the subsets of n elements of a given SetS.

