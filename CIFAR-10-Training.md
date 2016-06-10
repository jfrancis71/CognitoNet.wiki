CIFAR-10 Training

    <<CNNeuralCore.m

    <<CIFAR10\\Data.m

    SeedRandom[1234];
    CIFARNet1={
       PadFilterBank[2],ConvolveFilterBankToFilterBankInit[3,32,5],Tanh,
       MaxConvolveFilterBankToFilterBank,SubsampleFilterBankToFilterBank,
       PadFilterBank[2],ConvolveFilterBankToFilterBankInit[32,32,5],Tanh,
       MaxConvolveFilterBankToFilterBank,SubsampleFilterBankToFilterBank,
       PadFilterBank[2],ConvolveFilterBankToFilterBankInit[32,64,5],Tanh,
       MaxConvolveFilterBankToFilterBank,SubsampleFilterBankToFilterBank,
       AdaptorFilterBankTo1D[64,4,4],
       DropoutLayer[{1024},.5],
       FullyConnected1DTo1DInit[64*4*4,10],
       Softmax
    };

    CNMiniBatchTrainCategoricalModel[ CIFARNet1, TrainingSet[[ 1;;49000 ]], CNCategoricalLoss,
       CIFAR10CategoryIndexToLabelMap, {
       ValidationSet->TrainingSet[[ 49001;;50000]], Momentum->0.9, MomentumType->"Nesterov",
       EpochMonitor:>CNCheckpoint["CIFAR10\\CIFAR10Net1\\History"] }]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/CIFAR10/Net6MBDropout.jpg)

    CNCategoricalClassificationAccuracy[ 
       TrainingSet[[49001 ;; 50000]],
       CurrentModel,  CIFAR10CategoryIndexToLabelMap]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/CIFAR10/Out1.png)

This performance is about the same as other packages for a baseline performance. The state of the art is around 92-94%.
Those systems utilize locally connected layers and also normalization contrast layers. Neither of which are currently in CognitoNet (although they should be fairly straightforward to add).

This training session took a couple of days to run. It can be very useful to set the checkpoint to point onto a shared fileserver (or to use DropBox or Google Drive) to monitor the training session.

#Reference

   Alex Krizhevsky

   Ref: https://code.google.com/p/cuda-convnet/

   https://code.google.com/p/cuda-convnet/source/browse/trunk/example-layers/layers-80sec.cfg
