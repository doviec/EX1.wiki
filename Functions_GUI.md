# Functions_GUI class
**The Functions_GUI class implements the interface functions that represents a collection of functions that we can save from to a file or read from a file and represent them in a graphic window. This class uses StdDraw library that implements all the functions we need to be able to open and draw in the graphic window. We used a LinkedList of type function as a way of linking all our different functions, that we want to add to the graphic window, together.**

* Functions_GUI()- initializes the LinkList ‘funds’

* add(function e)- received a function and adds is to ‘funcs’ , returns true if the LinkedList changed as a result from the call. returns false if function e already existed and does not add it

* addAll(Collection<? extends function> c)- Adds all of the elements in the specified collection to ‘funcs’ returns true if this collection changed as a result of the call

* clear()- removes all of the elements from ‘funcs’ contains(Object o)- returns true if and only if ‘funcs’ contains at least one element e such that Objects.equals(o,e).

* containsAll(Collection<?> c)- returns true if this collection contains all of the elements in the specified collection

* isEmpty()- returns true if ‘funcs’ contains no elements

* iterator()- returns an iterator over the elements in ‘funds’

* remove(Object o)- removes a single instance of the specified element from ‘funcs’, if it is present

* removeAll(Collection<?> c)- removes all of ‘funcs’ elements that are also contained in the specified collection

* retainAll(Collection<?> c)- retains only the elements in ‘funcs’ that are contained in the specified collection

* size()- Returns the number of elements in this collection


* toArray()- returns an array containing all of the elements in ‘funcs’

* toArray(T[] a)- adds all elements of ‘funcs’ into an array of type and returns the array

* initFromFile(String file)- initializes a new collection of functions from a given son file

* saveToFile(String file)- saves a collection of functions to a given json file

* drawFunctions(width,height,Range rx, Range ry,resolution)- draws all the functions in the collection in a GUI window using the given parameters for the GUI windo and the range & resolution

