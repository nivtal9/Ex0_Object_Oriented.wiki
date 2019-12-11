# ComplexFunction Class
This class represents a Complex_Function of Polynoms
and can deal with arithmetic methods such as mult,divid, plus etc..

Complex Function has 3 main variables such as:
op - stand for Operation Like:plus,mult,divid etc..
right - stand for the right function of the Complex function
left - stand for the left function of the Complex Function (Can be a Complex Function as well)
**setters and getters and toString and Iterator Methods are not described in this page but excist in this class**
# Methods
## Constructors and Copy:
### initFromString(String s)
This Method take a Given String and Building From it a ComplexFunction/Polynom.

This Method is Working recursively and peeling the given String from inside to outside
and keeping the correct order of the String
     
* @param s - a String that represents a Complex Function
     
* @return a Complex Function Contains Operation and the Left and Right Sides of the Complex Function
### ComplexFunction()
Empty ComplexFunction
### ComplexFunction(String s, function left, function right)
This Method is a Constructor Of a Complex Function. it gets 3 Variables that represents an Operation
and function left and function right.
     
* @param s - a given string that represents an Operation such as Mult, Divid, Plus etc..
     
* @param left - a given Function that represents the left side of the Complex Function that we will build
     
* @param right - a given Function that represents the Right side of the Complex Function that we will build
### ComplexFunction(Operation o, function left, function right)
This Method is a Constructor Of a Complex Function. it gets 3 Variables that represents an Operation
and function left and function right.
     
* @param o - a given Operation
     
* @param left - a given Function that represents the left side of the Complex Function that we will build
     
* @param right - a given Function that represents the Right side of the Complex Function that we will build
### ComplexFunction(function f1)
This Method is a Constructor Of a Complex Function. it gets a function and convert it to a Complex Function
and if the Method Identify the function as a simple Polynom it will build a Complex Function with:
op=None left=Polynom right=null
     
* @param f1 - a given function that will be converted into Complex Function
### copy()
This Method Copy a Complex Function and return a copy of it
     
* @return a Copy of a Complex Function
## Arithmetic Methods:
### plus(function f1)
This Method can get 2 Complex Functions ans give them the Plus Operation
 
* @param f1 - the function that will get the Plus Operation with our Complex Function
### mul(function f1)
This Method can get 2 Complex Functions ans give them the Mult Operation
     
* @param f1 - the function that will get the Mult Operation with our Complex Function
### div(function f1)
This Method can get 2 Complex Functions ans give them the Divid Operation
     
* @param f1 - the function that will get the Divid Operation with our Complex Function
### max(function f1)
This Method can get 2 Complex Functions ans give them the Max Operation
     
* @param f1 - the function that will get the Max Operation with our Complex Function
### min(function f1)
This Method can get 2 Complex Functions ans give them the Min Operation
     
* @param f1 - the function that will get the Min Operation with our Complex Function
### comp(function f1)
This Method can get 2 Complex Functions ans give them the Comp Operation
     
* @Param f1 - the function that will get the Comp Operation with our Complex Function
### f(double x)
This Method return the Value of the Complex Function in point x that will be given
     
* @param x - The Double number that we will placing in the Complex Function.
     
* @return the Value of the Complex Function in point x
### equals(Object o)
This Method can get 2 Complex function and do an Equals test between them.

>      * This Method is not fully Working Because We not testing Equals deeply,
>      * we only check the outcome of a given x dot between -20 to 20 with jumping of 0.5 every iteration
>      * and return True if the outcome will be identical with all given dots.

     
* @param o Should be a Complex Function and if not, Throws an Exception
     
* @return True if the outcome will be identical with all given dots. if not return False.
## Private Methods:
### Operation_String(String s)
This Method is a Converter from String to an Operation
     
* @param s - a String that represents an Operation
     
* @return The String s as an Operation.
### String_Operation(Operation o)
This Method is a Converter from Operation to a String
     
* @param o - an Operation From a given Operation Bank
     
* @return The Operation o as a String.