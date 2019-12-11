# Monom Class
This class represents a simple "Monom" of shape a*x^b, where a is a real number and a is an integer (summed a none negative),
 * see: https://en.wikipedia.org/wiki/Monomial
The class implements function and support simple operations as: construction, value at x, derivative, add and multiply.

**setters and getters and toString are not described in this page but excist in this class**
# Methods
## Constructors and Copy:
### Monom(Monom ot) 
This Method builds a Monom From a Given Monos ot
     
* @param ot - a Monom that have coefficient and Power
### Monom(String s)
This Method gets a String and building from it a Monom
     
* @param s - a String that Contains a Monom
### Monom(double a, int b)
This Method gets two numbers (coefficient and power) and building from it a Monom
     
* @param a - Coefficient of Monom
     
* @param b - Power of Monom
### copy()
This Method returns a Copy of Our Monom in the formation of function
     
* This Method implements function class
## Arithmetic Methods
### add(Monom m)
This Method adds to our Monom a Given Monom m.
     
* it will be given us a msg if Monom m is not in the same power of our Monom
     
* @param m - a Given Monom
### derivative()
This method returns the derivative monom of this.
     
* @return the derivative monom of this
### equals(Object m)
This Method returns True if Our Monom Equals to Monom m by subtracting m from our Monom and check if the Monom isZero.
### f(double x)
This Method gets an x dot and giving the outcome of placing the x dot in the Monom
     
* @param x - double number
     
* @return the outcome of placing the x dot in the Monom
### isZero()
This Method Check if given Monom is zero.
     
* @return True if our Monom is zero, false if it doesnt
