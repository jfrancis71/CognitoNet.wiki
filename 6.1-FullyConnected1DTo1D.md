#Arguments

FullyConnected1DTo1D[biases,weights]

#Description

biases is a list of biases for each neuron in this layer. weights is an T * F shaped matrix where T is the number of neurons in this layer and F is the number of neurons in the previous layer.

FullyConnected1DTo1DInit[fromNeurons,toNeurones]

fromNeurons and toNeurons are integers representing the number of neurons in the previous layer and current layer respectively. This is a function which when evaluated will return a FullyConnected1DTo1D layer initialized with random weights using a Xavier type random initialization.