#Arguments

MaxPoolingFilterBankToFilterBank

#Description

This takes no arguments, and applies 2 * 2 Max convolution followed by 2 * 2 subsampling to each filter layer in the filter bank. So the filter bank in the output will be half the input resolution. The total number of filter layers in the filter bank is unchanged.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{{
      {{5.6, 3.4}, {3.4, 9.8}}
      }}, {MaxPoolingFilterBankToFilterBank}]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/MaxPoolingFilterBankToFilterBank/Out1.png)
