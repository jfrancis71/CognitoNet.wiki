#Arguments

MaxConvolveFilterBankToFilterBank

#Description

This takes no arguments, and performs 3 * 3 convolution of each filter layer in the input filter bank.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{{
         {{35.6, 3.4, 22.3}, {3.4, 9.8, 17}, {3.4, 8.9, 2.3}}
      }}, {MaxConvolveFilterBankToFilterBank}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/MaxConvolveFilterBankToFilterBank/Out1.png)
