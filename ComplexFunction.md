# Class ComplexFunction 
This class implements complex_function which extands function. This class holds a complex function which is made of an Operation and two functions. The data structure which holds this complex function is a binary tree, the root represents the operation and left and right are represented by a function each. A valid complexFunction has an two arguments for each operation: operation(function,function). The string representing the Complex Function may include spaces.

## Functions of class ComplexFunctions;

Constructors:
* •	ComplexFunction()
* •	ComplexFunction(function f)
* •	ComplexFunction(String string, function f1, function f2)
* •	ComplexFunction(Operation operation, function f1, function f2)

`plus(function f1)`- adds to this complex_function the f1 function

`mul(function f1)`- Multiply this complex_function with the f1 function.

`div(function f1)`- Divides this complex_function with the f1 function.

`max(function f1)`-Computes the maximum over this complex_function and the f1 function.

`min(function f1)`-Computes the minimum over this complex_function and the f1 function

`comp(function f1)`-This method wrap the f1 complex_function with this function: this.f(f1(x))

`Function left()`- returns the left side of the complex function - this side should always exists (should NOT be null).

`Function right()`-returns the right side of the complex function – this side might not exist (null)

`Operatin getOp()`-The complex_function operation: plus, mul, div, max, min, comp.

`chechkWhichOperation(String string)`-Checks which operation the string represents and returns the operation (throws exception if operation doesn’t match).

`checkWhichString(Operation operation)`- Checks which string the operation represents and returns the string (throws exception if operation doesn’t match).

`buildComplexFromString(String string)`-this method builds a complex function from a string recursively (separates from operation f1 and f2). It receives a string which will be divided to operation left and right.

`findMainComma(String string)`-this method assists the buildComplexFromString function to separate the given string by finding the comma that belongs to its Operation in the beginning of the string if we find a comma and the number of the left brackets are equal to the right brackets then we've found our comma that divides our string.

`f(double x)`-this method calculates the value of this complex function by a given number recursively. 

`initFromString(String s)`-this method gets a string and converts it to a complex function.

`mathOperation(function f1, Operation op)`- The method checks which operation it needs to add as root and checks which function it received and puts it as f2 (right) it recevies f1 which may be Monom Polynom or Complex function and an op - operation

`Copy()` this function copies this complex function to a new complex function and returns it. 

`toString()`-return a String representing this complex function.

`equals(Object obj)`- Indicates whether some other object is "equal to" this one in the range of [-100,100] with jumps of 0.1.

:skull_and_crossbones: :skull_and_crossbones: :skull_and_crossbones: **_****** ***There is a programming problem to check if two complex functions are equivalent  for any x between – ∞ and +∞ for obvious reasons therefore I’ve chosen a range with jumps of 0.1 to examine if both functions are equal for all these given points.******_** :skull_and_crossbones: :skull_and_crossbones: :skull_and_crossbones:


