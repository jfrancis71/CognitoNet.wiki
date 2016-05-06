#Arguments

ConvolveFilterBankToFilterBank[ convolveFilterBankTo2DList ]

#Description

convolveFilterBankTo2DList is a list of ConvolveFilterBankTo2D. This builds a new filter bank by applying each convolveFilterBankTo2D to the previous input.

#Example

The 2'nd layer of the CIFARNet1 builds a filter bank by applying several filter to the color image:

    <<CNNeuralCore.m

    CurrentModel = CNReadModel["CIFAR10\\CIFAR10Net1"]

    CNDescription[CurrentModel]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/ConvolveFilterBankToFilterBank/Out1.png)

    CurrentModel[[2, 1]] // Length

32

    Table[Image[CurrentModel[[2, 1, t, 2]], Interleaving -> False] //
       ImageAdjust, {t, 1, 32}]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/ConvolveFilterBankToFilterBank/Out2.png)

The 7'th layer also is a ConvolutionFilterBankToFilterBank layer. There are 32 input filter layers in the previous layer, as well as 32 in the output. Below we are visualizing for each of the output filter banks, the contribution from the 13'th input filter bank.

    CurrentModel[[7, 1]] // Length

32

    Table[Image[CurrentModel[[7, 1, t, 2, 13]]] // 
       ImageAdjust, {t, 1, 32}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/ConvolveFilterBankToFilterBank/Out3.png)