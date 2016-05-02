
#Example

    <<CNNeuralCore.m
    <<MNIST\\Data.m

    logisticNetInit = {
       Adaptor2DTo1D[28],
       FullyConnected1DTo1DInit[28*28, 10],
       Softmax};

    CNMiniBatchTrainCategoricalModel[ logisticNetInit, 
       TrainingSet[[1 ;; 59000]],
       CNCategoricalLoss,  MNISTCategoryIndexToLabelMap, 
       ValidationSet -> TrainingSet[[59001 ;; 60000]] ]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNMiniBatchTrainCategoricalModel/Out1.png)

It's a little slow. Let's add some momentum to this:

    CNMiniBatchTrainCategoricalModel[ logisticNetInit, 
       TrainingSet[[1 ;; 59000]], CNCategoricalLoss,  
       MNISTCategoryIndexToLabelMap, { 
          ValidationSet -> TrainingSet[[59001 ;; 60000]], 
          MomentumDecay -> 0.9  }]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNMiniBatchTrainCategoricalModel/Out2.png)

Let's have a look at the classification accuracy on that validation set:
    CNCategoricalClassificationAccuracy[  
       TrainingSet[[59001 ;; 60000]],
       CurrentModel, MNISTCategoryIndexToLabelMap ] 

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNMiniBatchTrainCategoricalModel/Out3.png)

This is about right for a simple logistic model.

We can save this model for later use:

    CNWriteModel["MNIST\\LogisticNet", CurrentModel]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNMiniBatchTrainCategoricalModel/Out4.png)
