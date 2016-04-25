#Arguments

Softmax

#Description

This takes no arguments, and applies the softmax function to the input. Softmax generalizes the logistic concept to the categorical distribution. Softmax function takes a vector of numbers and maps each of them into the domain [0,1] such that the sum adds to 1 and can be interpreted as a probability distribution over categories.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{
       {5.2, -3.6, 8.9}
    }, {Softmax}]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Softmax/Out1.png)
