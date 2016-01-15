The DynamicSystem Class is a python class defined by BMS core. It allows to define a complete model containing all the data for simulation.

# Defining a model
    import bms

## Defining the inputs
Inputs are special variable in the model which are not computed. See the [inputs list](Inputs)
Here we define a ramp named which name is e

    e=Ramp('e',1.)

## Defining Variables
Let's define a variable s which will be the output of a first order block

    s=bms.Variable('s')

## Defining Blocks
Let's define this block:
    from bms.blocks.continuous import ODE
    block=ODE(e,s,[1],[1,3])

## Defining the model
    te=10# time of end in seconds
    ns=2000 # number of time steps
    model=bms.DynamicSystem(te,ns,[block])

The blocks are given in a list as third argument

# Model methods

## Simulating
    model.Simulate()

## Plotting variables
    model.PlotVariables()

# Examples
[project examples folder ](https://github.com/masfaraud/BMSpy/tree/master/bms/examples)