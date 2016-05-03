#Cognito Layers

Cognito Layers are data structures which are packaged and tagged with a head, eg:
````
MNISTLeNet1={
   Convolve2DToFilterBankInit[4,5],Tanh,
   MaxPoolingFilterBankToFilterBank,
   ConvolveFilterBankToFilterBankInit[4,12,5],Tanh,
   MaxPoolingFilterBankToFilterBank,
   AdaptorFilterBankTo1D[12,4,4],
   FullyConnected1DToScalarInit[12*4*4,10],
   Softmax
};
````

These are all symbols and or heads which are not evaluated when the above line executes, except for the symbols ending in 'Init' which are functions. These functions evaluate to the relevant data structure with appropriately initialized weights.
