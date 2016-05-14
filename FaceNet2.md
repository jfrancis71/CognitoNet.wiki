This used a very similar network to FaceNet1, but we remove the padding from the layers.

    CurrentModel = {
       Convolve2DToFilterBankInit[32, 5], Tanh,
       MaxPoolingFilterBankToFilterBank,
       ConvolveFilterBankToFilterBankInit[32, 32, 5],
       Tanh,
       MaxPoolingFilterBankToFilterBank,
       ConvolveFilterBankToFilterBankInit[32, 64, 5],
       Tanh,
       MaxPoolingFilterBankToFilterBank,
       AdaptorFilterBankTo1D[64, 1, 1],
       FullyConnected1DToScalarInit[64 * 1 * 1],
       Logistic};

Note, this network is much faster than FaceNet1.

    CNDescription[CurrentModel, trainingSet[[1, 1]]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet2/OutDescription.png)


#Results

    CNCrossEntropyLoss[CurrentModel, trainingSet[[195001 ;; -1]]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet2/Out1.png)

    trainingSet[[195001 ;; -1]] // Length

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet2/Out2.png)

    positives = 
       Select[trainingSet[[195001 ;; -1]], #[[2]] == 1 &]; Length[positives]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet2/Out3.png)

    Count[CNForwardPropogate[positives[[All, 1]], CurrentModel], 
       x_ /; x < .5]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet2/Out4.png)

    negatives = 
       Select[trainingSet[[195001 ;; -1]], #[[2]] == 0 &]; Length[negatives]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet2/Out5.png)

    Count[CNForwardPropogate[negatives[[All, 1]], CurrentModel], 
       x_ /; x > .5]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet2/Out6.png)
