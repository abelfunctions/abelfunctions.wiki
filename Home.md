Welcome to the abelfunctions wiki!

What is abelfunctions?
----------------------

abelfunctions is a Python package for computing with Abelian function. It is 
primarily the Ph.D. research of Chris Swierczewski ([www](www.cswiercz.info)) 
under the guidance of Bernard Deconinck in the Applied Mathematics Department 
at the University of Washington. abelfunctions features include (or will 
include):

* Pusieux series expansions of plane algebraic curves
* integral basis
* monodromy
* homology
* cohomology
* computing on and with Riemann surfaces
* Abel map
* Riemann matrices and Riemann theta functions

You're welcome to contribute to this research! Please contact Chris via GitHub or Email. (cswiercz (at) gmail (got) com)

Installation
------------

TODO


Example Computations
--------------------

Here, we perform some example computations. First, let's compute the Puiseux
series of the plane algebraic curve $f: y^2 = x^2(x+1)$.

    >>> import sympy
    >>> from sympy.abc import x,y
    >>> from abelfunctions import puiseux
    >>> f = y**2 - x**2*(x+1)
    >>> p = puiseux(f,x,y,0,3)
    >>> sympy.pretty_print(p[0])
    ⎛      3    2    ⎞
    ⎜     T    T     ⎟
    ⎜T, - ── + ── + T⎟
    ⎝     8    2     ⎠

    >>> sympy.pretty_print(p[1])
    ⎛       3    2    ⎞
    ⎜      T    T     ⎟
    ⎜-T, - ── - ── + T⎟
    ⎝      8    2     ⎠



    
