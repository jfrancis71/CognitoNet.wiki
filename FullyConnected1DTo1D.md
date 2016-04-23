#Arguments

FullyConnected1DTo1D[biases, weights]

#Description

This supports the fully connected layer.

biases is a vector of biases for each neuron in this layer. weights is a matrix. The number of rows in the weights matrix should equal the length of the biases vector.

#Initialization Function
FullyConnected1DTo1DInit[srcNeurons, dstNeurones]

srcNeurons and dstNeurons are integers representing the number of neurons in the previous layer and the fully connected layer respectively. This is a function which when evaluated will return a FullyConnected1DTo1D layer initialized with random weights using a Xavier type random initialization.

#Example

Let's build a small neural net to solve the XOR problem.

First we build our hidden layer:

    <<CNNeuralCore.m
    hiddenLayer = FullyConnected1DTo1D[{-5, -15}, {{10, 10}, {10, 10}}];
    inputs = {{0, 0}, {0, 1}, {1, 0}, {1, 1}};
    CNForwardPropogate[inputs, {hiddenLayer}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/FullyConnected1DTo1D/ExampleOut1.png)

The first neuron in the hidden layer is on if either of the two input neurons are on. The second neuron is on only if both of the two input neurons are on.

We can go on to build an output layer and complete the XOR network:

    outputLayer = FullyConnected1DTo1D[{-5}, {{10, -20}}];
    XORNetwork = {hiddenLayer, Logistic, outputLayer, Logistic};
    CNForwardPropogate[inputs, XORNetwork][[All, 1]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/FullyConnected1DTo1D/ExampleOutnew2.png)