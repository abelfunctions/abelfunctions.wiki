Welcome to the abelfunctions wiki!

**NOTE**: *This wiki is very outdated. A current piece of documentation will be available by March 2014. Apologies for the inconvenience!* -- Chris

What is abelfunctions?
======================

abelfunctions is a Python package for computing with Riemann Surfaces
and Abelian functions. It is the Ph.D. research of Chris Swierczewski
([www](www.cswiercz.info)) under the guidance of Bernard Deconinck
([www](depts.washington.edu/bdecon)) in the Applied Mathematics
Department at the University of Washington.

Here is a summary of the main features of abelfunctions. Follow the
links to see examples of the given topic.

* Algebraic Curves and Riemann Sufaces:

    - [Pusieux Series](wiki/Puiseux-Series): local series expansions of
      places on a curve / Riemann Surface

    - [Integral Basis](wiki/Integral-Basis): basis for the integral closure
      of the algebraic function field of the curve

    - Holomorphic Differentials: a basis for the space of holomorphic
      differentials defined on the curve

    - Monodromy: the monodromy group of the branch point of the curve

    - Homology: a basis for first homology of the curve; a collection
      of linearly independent paths on the Riemann surface

    - Period Matrix: the period matrix corresponding to the curve

* Abel Map:

* Riemann matrices  

* [Riemann Theta Functions](wiki/Riemann-Theta-Functions): all Abelian
  functions can be written as rational functions of the Riemann theta
  function and its derivatives

You're welcome to contribute to this research! Please contact Chris
via GitHub or Email. (cswiercz (at) gmail (got) com)


Prerequisites and Installation
==============================

Please see the
[README](https://github.com/cswiercz/abelfunctions/blob/master/README.rst)
for instructions on how to obtain and install this software.


A Quick Introduction
====================

Here, we perform some example computations. First, let's compute the Puiseux
series of the plane algebraic curve $f: y^2 = x^2(x+1)$.

    >>> import sympy
    >>> from sympy.abc import x,y,T
    >>> from abelfunctions import puiseux
    >>> f = y**2 - x**2*(x+1)
    >>> p = puiseux(f,x,y,0,nterms=3,parametric=T)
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


Computing with Riemann theta functions:

    >>> from abelfunctions import RiemannTheta
    >>> import numpy
    >>> Omega = numpy.matrix([[1j,-0.5],[-0.5,1j]])
    >>> z = [0.1+0.2j, 0.3+0.4j]
    >>> RiemannTheta(z,Omega)
    (1.02975400265-0.532395718212j)

    
