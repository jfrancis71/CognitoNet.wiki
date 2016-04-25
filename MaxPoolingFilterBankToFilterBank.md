#Arguments

MaxPoolingFilterBankToFilterBank

#Description

This takes no arguments, and applies 3 * 3 Max Pooling to each filter layer in the filter bank.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{{
      {{5.6, 3.4}, {3.4, 9.8}}
      }}, {MaxPoolingFilterBankToFilterBank}]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/MaxPoolingFilterBankToFilterBank/Out1.png)
