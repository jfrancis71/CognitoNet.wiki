    SeedRandom[1234];
    MNISTLeNet1={
       Convolve2DToFilterBankInit[4,5],Tanh,
       MaxPoolingFilterBankToFilterBank,
       ConvolveFilterBankToFilterBankInit[4,12,5],Tanh,
       MaxPoolingFilterBankToFilterBank,
       AdaptorFilterBankTo1D[12,4,4],
       FullyConnected1DToScalarInit[12*4*4,10],
       Softmax
    };

The _LayerName_ Init entries are not layer types. They are helper functions which construct the layer of the relevant type and apply some sensible random initialization scheme, such as Xavier initialization. As an alternative it is perfectly possible to enter the layer in directly, but if the layer definition is complex, this is likely to be error prone, hence the helper _LayerName_ Init functions.

For example, FullyConnected1DTo1DInit[12 * 4 * 4,10] evaluates to a FullyConnected1DTo1D layer with 12 * 4 * 4 = 192 input neurons and 10 output neurons. It will be preinitialized with random biases and weights.

The SeedRandom is there to ensure consistency between runs and helps with debugging.

The network defined in this example can be used in any of the functions which accept a neural network as a parameter. However, as it has randomly initialized weights, it is unlikely to give sensible answers. It will need to be trained first. This data structure here is a static data structure, there is no in-place modification during training. Generally the training algorithms will accept an input neural network as an argument, then initialize and optimize CurrentModel iteratively.