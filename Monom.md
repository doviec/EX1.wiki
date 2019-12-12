# Class monom
Monom has two objects: power (int) which represents the exponent of the monom and the other object is coefficient (double) which holds the valid coefficient of the monom. A valid Monom is one from the shape of aX^b and may have the plus and minus symbols at a beginning of a monom, 'a' - can be a double only, and 'b' - may only b a valid int. A monom can have only the a factor or ax however if it has the b factor it has to come after the ^ symbol which comes after a/x factors.
To initiate a Monom by a string it has to be a valid string which means it may not include symbols which aren’t numbers or ‘x’ ‘^’ ‘.’ The string representing the Monom may include spaces and may not be empty or include just spaces. 

**Functions of class Monom;**

* Derivative-this method returns the derivative of Monom.

* F(double x)-this method returns the value of the monom by a given x(double)-f(x).

* isZero- this method returns true if the coefficient is zero.

* Monom(String s)- by a given string this method checks if its valid and adds to monom’s parameters its values.

* Add(monom m)- this method adds two monoms to one single monom only if they hold the same power.

* Subtract(Monom m) this method subtracts two monoms to one single monom only if they hold the same power.

* Multiply(Monom m) -this method multiplies two monoms to one single monom.
* Equals(Object obj)-this method returns true if this Monom and a given Object are equivalent. 

* toString() this method prints the monom.

* checkString(Stirng s) this method checks if our string represents a valid monom (for example, may have spaces but not characters that aren’t mathematics).

* isZero(String s)- this method checks if the string is equivalent to the monom zero.
* Parse(String expression)-function that returns its string numeric value with its negative/positive symbol.

* initFromString(String s)-this method gets a string and converts it to a Monom.

* Function copy() this methos copies this Monom to a new one and returns it

