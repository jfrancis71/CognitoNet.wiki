#Arguments

Dropout[ dims, prob ]

#Description

This implements dropout. dims describes the shape of the layer to be dropped out. prob is currently not used, but maybe in the future. It would represent the probability of dropout, which is currently fixed at 0.5



#Example

    <<CNNeuralCore.m
    CurrentModel = CNReadModel["CIFAR10\\CIFAR10Net1"];

    CNDescription[CurrentModel]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Dropout/Out1.png)

    CurrentModel[[-3]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Dropout/Out2.png)

#Implementation Notes

At test time, the activations are not dropped, all are simply halved to maintain the same expected value for the following layer. Dropout is only implemented in the training phase. The implementation is that the training algorithm must scan the neural network for any Dropout layers and then it replaces them with DropoutLayerMask where this layer specifies the exact dropout mask to be used, enabling it to forward and backpropogate correctly. The trainer ensures that each input example receives it's own separate mask and is resampled (to generate different masks) on each minibatch/epoch run.

#Reference

Ref: https://www.cs.toronto.edu/~hinton/absps/JMLRdropout.pdf
