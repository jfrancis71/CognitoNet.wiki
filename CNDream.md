#Arguments

CNDream[ network, inputDims, neuron, opts ]

#Description

This is a bit like the Google Deep Dream engine. It enables you to ask what input pattern would maximally stimulate a neuron. Normally for a binary classification problem you would specify the output neuron, but you can probe any neuron in the network.

#Example

    model = CNReadModel["NoEntry5\\Detector2"];
    Monitor[CNDream[
       ReplacePart[CNConvertGPUToCPU[model], 12 -> Adaptor2DTo1D[1]],
       {32, 32}, {13}, StepSize -> .01], 
       Show[updateStep[[1]] // Image, ImageSize -> Medium]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNDream/NoEntryOut.png)
