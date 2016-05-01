    <<CNNeuralCore.m
    XORInit = {
      FullyConnected1DTo1DInit[2, 2],
      Logistic,
      FullyConnected1DToScalarInit[2],
      Logistic};

    trainingSet = { {0, 0} -> 0, {0, 1} -> 1, {1, 0} -> 1, {1, 1} -> 0 };

    MyTrainedModel = 
       CNTrainModel[ XORInit, trainingSet, 
       CNCrossEntropyLoss, {MaxEpoch -> 2500, LearningRate -> 1}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNTrainModel/Out1.png)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNTrainModel/Out2.png)


    CNForwardPropogate[trainingSet[[All, 1]], MyTrainedModel]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNTrainModel/Out3.png)


We can try and add some momentum to the training process to speed it up:

    MyTrainedModel = 
       CNTrainModel[ XORInit, trainingSet, 
       CNCrossEntropyLoss, {MaxEpoch -> 500, MomentumDecay -> 0.9, 
       LearningRate -> 1}]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNTrainModel/Out4.png)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNTrainModel/Out5.png)


    CNForwardPropogate[trainingSet[[All, 1]], MyTrainedModel]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNTrainModel/Out6.png)
