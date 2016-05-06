#Arguments

SubsampleFilterBankToFilterBank

#Description

This takes no arguments, and subsamples each filter layer in the input filter bank. So the output will have the same number of filter layers, but each filter layer will be of half the width and height.

#Example

    <<CNNeuralCore.m
    CNForwardPropogate[{
       {{{4.5, 8.9, 7.8, 4.2},
         {3.4, 1.3, 6.2, 9.6},
         {7.4, 7.3, 9.2, 8.6},
         {2.4, 2.3, 4.2, 3.6}
       }
      }
    }, {SubsampleFilterBankToFilterBank}]


![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Layers/SubSampleFilterBankToFilterBank/Out1.png)
