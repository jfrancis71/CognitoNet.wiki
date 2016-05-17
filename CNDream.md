#Arguments

CNDream[ network, inputDims, neuron, opts ]

#Description

This is a bit like the Google Deep Dream engine. It enables you to ask what input pattern would maximally stimulate a neuron. Normally for a binary classification problem you would specify the output neuron, but you can probe any neuron in the network.

#Example

    AbsoluteTiming[Show[Monitor[
    
       Dream[
          detector1, {32, 32}, {15}, {StepSize -> 1, Momentum -> 0.9, 
          MomentumType -> "Nesterov", MaxIterations -> 500, 
          StepMonitor :> ((mon = #) &)}],
    
    Show[mon // Image, ImageSize -> Medium]] // Image, ImageSize -> Medium]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNDream/NoEntryOut.png)

This looks like there are two smaller no entry signs here, which suggests I may not have done a very good job of normalising my training set for scale. It's a patch based detector so a sign should really fill most of the patch. We want a small amount of scale invariance, but not too much as in typical use it is driven through routines which adjust for translation and large scale scale invariance.