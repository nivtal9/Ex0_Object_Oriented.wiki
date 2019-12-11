# Polynom Class
 * This class represents a Polynom with add, multiply functionality, it also should support the following:
 * 1. Riemann's Integral: https://en.wikipedia.org/wiki/Riemann_integral
 * 2. Finding a numerical value between two values (currently support root only f(x)=0).
 * 3. Derivative 

**setters and getters and toString and Iteration Methods are not described in this page but excist in this class**
# Methods
## Constructors and Copy:
### Polynom()
* Zero (empty polynom)
### Polynom(String s)
init a Polynom from a String such as:
     
*  {"x", "3+1.4X^3-34x", "(2x^2-4)*(-1.2x-7.1)", "(3-3.4x+1)*((3.1x-1.2)-(3X^2-3.1))"};
     
* @param s: is a string represents a Polynom
## copy()
create a deep copy of this Polynom
     
* @return a deeply copy of our Polynom
## Arithmetic Methods:
### add(Monom m1)

### add(Polynom_able p1)
 Add p1 to this Polynom
     
* @param p1 - Polynom that will be added to our Polynom

### area(double x0, double x1, double eps)
This Method return the Positive (above x) area between two dots
### derivative()
Compute a new Polynom which is the derivative of this Polynom
     
* @return a derivative Polynom
### equals(Object p1)
Test if this Polynom is logically equals to p1.
     
* @param p1
     
* @return true if this polynom represents the same function as p1
### f(double x)
return this Polygon value at p(x)
### initFromString(String str)
This Method implements function class and basically genrate a Polynom From string
### isZero()
Test if this is the Zero Polynom
     
* @return True if the Polynom is Empty
### multiply(Monom m1)
Multiply this Polynom by Monom m1
     
* @param m1 Given Monom that will be Multiply to our Polynom
### multiply(Polynom_able p1)
Multiply this Polynom by Polynom p1
     
* @param p1 Given Polynom that will be Multiply to our Polynom
### root(double x0, double x1, double eps)
assuming (f(x0)*f(x1)<=0, returns f(x2) such that:	


*  (i) x0<=x2<=x2 & 

*  (ii) {f(x2)<eps
### substract(Polynom_able p1)
Subtract p1 from this Polynom
     
* @param p1 a given Polynom that will be substracted from our Polynom
## Private Methods:
### Org()
This Method delete all Monom's with 0 Coefficient