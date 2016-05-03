    <<CNNeuralCore.m

    <<MNIST\\Data.m

    MNISTLeNet1Init = {
       Convolve2DToFilterBankInit[4, 5], Tanh,
       MaxPoolingFilterBankToFilterBank,
       ConvolveFilterBankToFilterBankInit[4, 12, 5], Tanh,
       MaxPoolingFilterBankToFilterBank,
       AdaptorFilterBankTo1D[12, 4, 4],
       FullyConnected1DTo1DInit[12*4*4, 10],
       Softmax
    };

    CNMiniBatchTrainCategoricalModel[MNISTLeNet1Init, 
       TrainingSet[[1 ;; 59000]], CNCategoricalLoss,
       MNISTCategoryIndexToLabelMap,
       {ValidationSet -> TrainingSet[[59001 ;; 60000]],
          MomentumDecay -> 0.9,
          MomentumType -> "Nesterov",
          EpochMonitor :> CNCheckpoint["MNIST\\LeNet1History\\LeNet1Hist"]
    }]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/LeNet1/Out1.png)


    CNCategoricalClassificationAccuracy[ 
       TrainingSet[[59001 ;; 60000]], CurrentModel, MNISTCategoryIndexToLabelMap]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/LeNet1/Out2.png)


#Reference
   See Yann Le Cunn et al 1995:
   Network Architecture: Convolutional Network (see Figure 1 in below paper)

   http://yann.lecun.com/exdb/publis/pdf/lecun-95b.pdf
