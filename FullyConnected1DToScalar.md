#Arguments

FullyConnected1DToScalar[bias, weights]

#Description

This supports the fully connected layer to a scalar number layer. Can use in any situation where you have a single neuron output.

bias is a bias for the neuron in this layer. weights is a vector. The length of the weights vector should equal the number of incoming neuron connections

#Initialization Function
FullyConnected1DToScalarInit[srcNeurons]

srcNeurons is an integer representing the number of neurons in the previous layer. This is a function which when evaluated will return a FullyConnected1DToScalar layer initialized with random weights using a Xavier type random initialization.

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

    outputLayer = FullyConnected1DToScalar[-5, {{10, -20}}];
    XORNetwork = {hiddenLayer, Logistic, outputLayer, Logistic};
    CNForwardPropogate[inputs, XORNetwork][[All, 1]]
