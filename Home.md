Welcome to the abelfunctions wiki!

What is abelfunctions?
----------------------

abelfunctions is a Python package for computing with Abelian function. It is 
primarily the Ph.D. research of Chris Swierczewski ([www](www.cswiercz.info)) 
under the guidance of Bernard Deconinck in the Applied Mathematics Department 
at the University of Washington. abelfunctions features include (or will 
include):

* [Pusieux series](https://github.com/cswiercz/abelfunctions/wiki/Puiseux-Series) expansions of plane algebraic curves
* [integral basis](https://github.com/cswiercz/abelfunctions/wiki/Integral-Basis) of algebraic function fields
* monodromy
* homology
* cohomology
* computing on and with Riemann surfaces
* Abel map
* Riemann matrices  
* [Riemann theta functions](https://github.com/cswiercz/abelfunctions/wiki/Riemann-Theta-Functions)

You're welcome to contribute to this research! Please contact Chris via GitHub or Email. (cswiercz (at) gmail (got) com)

Prerequisites
-------------

abelfunctions runs well with either the Enthought Python Distribution 
(http://enthought.com/products/epd.php) or Sage (http://www.sagemath.org).
Specifically, abelfunctions requires the following Python packages

  * numpy
  * scipy
  * sympy
  * networkx

Additionally, you need PARI/GP installed. You can easily obtain it by
following these instructions:

  1) Download the package:

    $ curl -O http://pari.math.u-bordeaux.fr/pub/pari/unix/pari.tgz

  2) Unpack:

    $ tar -xzf pari.tgz

  3) Configure and build:

    $ cd pari
    $ ./Configure
    $ make build

  4) Install: (may require root permissions)

    # make install
	      

Installation
------------

**Download the Code**. There are two ways to do this:
    
  1) Download and extract a zipfile. First, go to the abelfunctions 
     homepage https://github.com/cswiercz/abelfunctions. Then, click on
     the button labeled "ZIP" near the top of the page.

  2) If you have git (http://git-scm.com/) installed, run

    $ git clone git://github.com/cswiercz/abelfunctions.git

**Basic Installation**. Enter the main directory, abelfunctions, and run:

    # python setup.py install

**Sage Installation**. Enter the main directory, abelfunctions, and run:

    $ make spkg
    $ sage -i abelfunctions.spkg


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


Computing with Riemann theta functions:

    >>> from abelfunctions import RiemannTheta
    >>> import numpy
    >>> theta = RiemannTheta()        # this is old behavior. Will be changed.
    >>> Omega = numpy.matrix([ [1j,-0.5],[-0.5,1j] ])
    >>> z = [0.1+0.2j, 0.3+0.4j]
    >>> theta(z,Omega,prec=1e-16)     # default precision is 1e-8
    (1.02975400265-0.532395718212j)

    
