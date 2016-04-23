#Arguments

Convolve2DToFilterBank[filterList]

#Description

filterList is a list of Convolve2D layers. So Convolve2DToFilterBank is a sort of composite layer which is treated as a single layer in the neural network, but is actually made of several Convolve2D layers. This enables the neural network to have multiple convolutions going on within a feed forward architecture.

#Example

Here we can visualize these convolutions that occur at the first stage of the LeNet1 network for the MNIST problem:

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Convolve2DToFilterBank/Example1.png)