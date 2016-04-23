#Arguments

ConvolveFilterBankTo2D[ bias, kernels ]

#Description

bias is a scalar machine number indicating the bias of this layer, i.e. all neurons in this layer have this same bias.
kernels is a list of 2D convolutional kernels. Each of these convolutional kernels is applied one to one to each filter layer in the input filter bank and then summed. So the number of convolutional kernels should match the number of filter layers in the previous filter bank.

Effectively this is really a convolution in 2D, but the resulting layers are simply summed. Although we are doing a linear sum across these layers, there is no need to provide a weight for how to weigh that sum explicitly. This is because you can just alter the kernel weights for that input filter.

#Example

Normally we would learn these kernels in a neural network training session. But here we show we can build a filter bank with edge detection in the two directions, horizontal and vertical, and then use ConvolveFilterBankTo2D to combine these into a single 2D layer.

    im = CNImportImage[
       "https://sites.google.com/site/julianwfrancis/about-me/me3.png?attredirects=0", 128]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/ConvolveFilterBankTo2D/Out1.png)

    CNForwardPropogate[im, {
       Convolve2DToFilterBank[{
          Convolve2D[0, {{-1, 0, 1}, {-2, 0, 2}, {-1, 0, 1}}],
          Convolve2D[0, {{-1, 0, 1}, {-2, 0, 2}, {-1, 0, 1}} // Transpose]
       }],
       ConvolveFilterBankTo2D[0., {
          {{1}},
          {{1}}}]
    }] // Reverse // Image

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/ConvolveFilterBankTo2D/Out2.png)