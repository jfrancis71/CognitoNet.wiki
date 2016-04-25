#Arguments

Tanh

#Description

This takes no arguments, and applies the Tanh function pointwise to each element in the layer. The layer can be any machine sized array, eg 1D vector, a 2D array or a filterbank.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{5.6, -3.2}, {Tanh}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Tanh/Out1.png)
