# BMSpy
# Block Model Simulator for python

BMS is a block model time simulator: it computes time values of time functions (called variables) linked by blocks which represent equations and behaviors between them.
A model (class DynamicSystem) contains blocks, which contains the variables.

BMS is designed as a lightweight, easy to automatize, open-source equivalent to Matlab's Simulink.

![Electric motor example](http://masfaraud.fr/img/ex_motor1.png)

There is no graphical interface for now, just a python package with model and blocks definition. The model can draw itself for visualisation.

See in example folder for practical usage.

## Requirements
* Numpy
* Networkx
* Matplotlib

## Links
https://pypi.python.org/pypi/bms