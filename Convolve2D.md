#Arguments

Convolve2D[bias, kernel]

#Description

This supports a single convolutional layer. bias is a scalar machine number, and kernel is a 2D matrix of numbers representing the convolutional kernel.

#Example

The parameters for this layer are normally learnt in training. However we can imagine a network having learnt a Sobel vertical edge detector: (Note this Reverse should come out after retraining)

    CNForwardPropogate[ CNImportImage[ 
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Layers/Convolve2D/SmallSailBoat.jpg)

    , 128], {Convolve2D[ 0, {{-1,0,1}, {-2,0,2}, {-1,0,1}} ]} ] // Image

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Layers/Convolve2D/Out1.jpg)
