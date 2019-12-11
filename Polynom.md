# Class Polynom
**Class Polynom is a class which constructs Polynom which is represented by a hashmap of monoms and the class has a variety of functions that w can use on the polynom. The class user the help of class monom to make sure we have a valid polynom and for assistant with a few of the functions.**
**Examples for correct Polynoms: “x”,”x^2  + 3x +4x^43-43”,”43 -x”. (spaces are allowed and +/- symbols). Polynom may not include parenthis in addition to monom’s regulations.**
 
* Polynom(string s)- this method adds monoms to our new hashmap and uses class monom to check if the string is a valid monoms.

* Double f(double x)-with the help of f function in monom class this method returns the value of the Polynom by a given x.

* deleteMonomIfZero(Monom m1)-deletes a monom if its coefficient is zero.

* Add(Polynom_able p1) adds to our Polynom a given polynom_able.

* Add(Monom m1) adds a monom to our polynom & deletes it if its zero.

* Subtract(Monom m1) subtracts a monom from the polynom & deletes it if its zero.

* Subtract(Polynom_able p1) subtracts a polynom from the polynom.

* Multiply(Polynom_able p1) adds a polynom to a polynom.

* Equals(Object obj) checks if this polynoms and an Object are equal.

* isZero() checks if the polynom is zero.

* Root(…)-gets two double values and epsilon and returns if there is a value between the two that gives us zero if we send it to f(x) and is smaller then epsilon.

* Copy() this method returns a polynom_able which is a copy of our polynom.

* Derivative() returns the polynom with its derivative values.

* Area(…)-gets two double values abd epsilon and returns the are of the function between and the x axis.

* Iterator()-with this method we may iterate through  hashmap or polynom etc. and get its values (monom etc.).

* covertMapToList()- this method is used to copy a hashmap to an arraylist. Used for the iterator function to prevent us from trying to acsses  data which does not exist (null).

* Multiply (Monom m1) this method multiplies our Polynom by one monom.

* toString()- this method prints our Polynom.

* initFromString(String s)-this method gets a string and converts it to a Polynom.

* Function copy() this methos copies this Polynom to a new one and returns it

