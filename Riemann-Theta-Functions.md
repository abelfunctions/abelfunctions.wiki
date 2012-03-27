The Riemann theta function:

\[ 
   \theta(z , \Omega) = \sum_{n \in \mathbb{Z}^g}
    e^{2 \pi i \left( \frac{1}{2} n \cdot \Omega n + z \cdot n \right)}
\]

To compute the Riemann theta function we first need to create a Riemann matrix.
`RiemannTheta` requires a Numpy matrix:

    >>> from abelfunctions import RiemannTheta
    >>> import numpy
    >>> theta = RiemannTheta()        # this is old behavior. Will be changed.
    >>> Omega = numpy.matrix([ [1j,-0.5],[-0.5,1j] ])
    >>> z = [0.1+0.2j, 0.3+0.4j]
    >>> theta(z,Omega,prec=1e-16)     # default precision is 1e-8
    (1.02975400265-0.532395718212j)