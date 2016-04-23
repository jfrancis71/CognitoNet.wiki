#Arguments

Convolve2D[bias, kernel]

#Description

This supports a single convolutional layer. bias is a scalar machine number, and kernel is a 2D matrix of numbers representing the convolutional kernel.

#Example

The parameters for this layer are normally learnt in training. However we can imagine a network having learnt a Sobel vertical edge detector: (Note this Reverse should come out after retraining)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Convolve2D/Example1.png)