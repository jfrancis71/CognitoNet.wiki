#Arguments

PadFilter[ padding ]

#Description

This applies padding of size padding to each side of each filter layer in the input filter bank. So if padding was set to 3 the output would have the same number of filter layers in each filter bank, but each filter layer would lengthen by 6.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{
       {{4.5, 8.9, 7.8, 4.2},
        {3.4, 1.3, 6.2, 9.6},
        {7.4, 7.3, 9.2, 8.6},
        {2.4, 2.3, 4.2, 3.6}}
    }, {PadFilter[2]}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/PadFilter/Out1.png)
