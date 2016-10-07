The neural network data structure is comprised of a list of layers.

Many layer types are supported:

1 Linear Layers:
* [FullyConnected1DTo1D](https://github.com/jfrancis71/CognitoNet/wiki/FullyConnected1DTo1D)
* [Convolve2D](https://github.com/jfrancis71/CognitoNet/wiki/Convolve2D)
* [Convolve2DToFilterBank](https://github.com/jfrancis71/CognitoNet/wiki/Convolve2DToFilterBank)
* [ConvolveFilterBankTo2D](https://github.com/jfrancis71/CognitoNet/wiki/ConvolveFilterBankTo2D)
* [ConvolveFilterBankToFilterBank](https://github.com/jfrancis71/CognitoNet/wiki/ConvolveFilterBankToFilterBank)

2 Non-Linear Layers:
* [Logistic](https://github.com/jfrancis71/CognitoNet/wiki/Logistic)
* [Tanh](https://github.com/jfrancis71/CognitoNet/wiki/Tanh)
* [ReLU](https://github.com/jfrancis71/CognitoNet/wiki/ReLU)
* [MaxPoolingFilterBankToFilterBank](https://github.com/jfrancis71/CognitoNet/wiki/MaxPoolingFilterBankToFilterBank)
* [MaxConvolveFilterBankToFilterBank](https://github.com/jfrancis71/CognitoNet/wiki/MaxConvolveFilterBankToFilterBank)
* [Softmax](https://github.com/jfrancis71/CognitoNet/wiki/Softmax)

3 Reshaping Layers:
* [AdaptorFilterBankTo1D](https://github.com/jfrancis71/CognitoNet/wiki/AdaptorFilterBankTo1D)
* [PadFilterBank](https://github.com/jfrancis71/CognitoNet/wiki/PadFilterBank)
* [SubsampleFilterBankToFilterBank](https://github.com/jfrancis71/CognitoNet/wiki/SubsampleFilterBankToFilterBank)
* [PadFilter](https://github.com/jfrancis71/CognitoNet/wiki/PadFilter)

4 Utility Layers
 * [Dropout](https://github.com/jfrancis71/CognitoNet/wiki/Dropout)

5 GPU Layers
 * [GPU](https://github.com/jfrancis71/CognitoNet/wiki/GPU-Layers)


The neural network data structure holds all the parameters relevant for defining a neural network, eg biases for all the neurons in the model and all the weights and convolutional weight masks. This is typically around 500KB of data for the types of neural models this library is designed to work with.

All the Neural Network layers are defined in the file CNNeuralLayers.m