#Arguments

AdaptorFilterBankTo1D[ noOfFilters, height, width ]

#Description

This just collapses the array into a vector. It can then be passed onto layers such as FullyConnected1DTo1D which expect vectors. It needs to know the shape of the array so that it can reproduce this shape when backpropogating the errors. noOfFilters is the number of filter layers in the input filter bank.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{
       {{{4.5, 8.9}, {3.4, 2.3}},
       {{9.5, 4.9}, {8.4, 2.3}}
       }
    }, {AdaptorFilterBankTo1D[1, 2, 2]}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Logistic/Out1.png)
