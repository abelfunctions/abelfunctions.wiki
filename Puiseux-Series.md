Let f(x,y) be in k[x,y] such that f is *absolutely irreducible*; meaning that f is irreducible in every algebraic closure of k. Then the roots of f, when considered as a y-polynomial in k[x][y], are *Puiseux series* in x.

Puiseux series are formal series in fractional powers of (x-a):

\[ k(( (x-a)^{1/e} )) \]

Some terms of the Puiseux series may be negative, this which case the series is *singular*. Geometrically, each Puiseux series of an algebraic curve at a point x=a is a local expansion of a sheet of its corresponding Riemann surface at that x-point.

The algorithm imlpemented in `abelfunctions` is based on Duval [1].

# Computing Puiseux Series #

To compute Puiseux series using `abelfunctions`, begin with defining a polynomial in two variables.

    >>> from sympy.abc import x,y
    >>> f = y**8 + x*y**5 + x**4 - x**6

The curve f above is irreducible over Q[x,y] and has eight sheets. For ease of reading we compute a parameterized form of the Puiseux series: \[ x = x(T), y = y(T).\]

    >>> from abelfunctions import puiseux
    >>> puiseux(f,x,y,a=0,n=3,parameterized=True)
    [OUTPUT]

### References ###

[1] Dominique Duval, *"Rational Puiseux expansions"*, *Composito Mathematica* v. 70, no. 2 (1989), p. 119-154.