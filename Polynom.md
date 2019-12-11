# Polynom Class
 * This class represents a Polynom with add, multiply functionality, it also should support the following:
 * 1. Riemann's Integral: https://en.wikipedia.org/wiki/Riemann_integral
 * 2. Finding a numerical value between two values (currently support root only f(x)=0).
 * 3. Derivative 

**setters and getters and toString are not described in this page but excist in this class**
# Methods
## Constructors and Copy:
### Polynom()
* Zero (empty polynom)
### Polynom(String s)
init a Polynom from a String such as:
     
*  {"x", "3+1.4X^3-34x", "(2x^2-4)*(-1.2x-7.1)", "(3-3.4x+1)*((3.1x-1.2)-(3X^2-3.1))"};
     
* @param s: is a string represents a Polynom
## copy()

## Arithmetic Methods:
### add(Monom m1)

### add(Polynom_able p1)

### area(double x0, double x1, double eps)

### derivative()

### equals(Object p1)

### f(double x)

### initFromString(String str)

### isZero()

### multiply(Monom m1)

### multiply(Polynom_able p1)

### root(double x0, double x1, double eps)

### substract(Polynom_able p1)

## Private Methods:
### Org()
This Method delete all Monom's with 0 Coefficient