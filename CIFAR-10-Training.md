CIFAR-10 Training

    <<CNNeuralCore.m

    <<CIFAR10\\Data.m

    SeedRandom[1234];
    CIFARNet5={
       PadFilterBank[2],ConvolveFilterBankToFilterBankInit[3,32,5],Tanh,
       MaxConvolveFilterBankToFilterBank,SubsampleFilterBankToFilterBank,
       PadFilterBank[2],ConvolveFilterBankToFilterBankInit[32,32,5],Tanh,
       MaxConvolveFilterBankToFilterBank,SubsampleFilterBankToFilterBank,
       PadFilterBank[2],ConvolveFilterBankToFilterBankInit[32,64,5],Tanh,
       MaxConvolveFilterBankToFilterBank,SubsampleFilterBankToFilterBank,
       Adaptor3DTo1D[64,4,4],
       FullyConnected1DTo1DInit[64*4*4,10],
    Softmax
    };

    CNMiniBatchCategoricalTrain[ trainingSet[[ 1;;49000 ]], CNClassificationLoss, ... ]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/CIFAR10/Net6MBDropout.jpg)

Compute output

This training session took a couple of days to run. It can be very useful to set the checkpoint to point onto a shared fileserver (or to use DropBox or Google Drive) to monitor the training session. 