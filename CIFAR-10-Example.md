First download and install a pretrained CIFAR-10 model:

Go to <https://sites.google.com/site/julianwfrancis/cognitonet-pretrained-models>
and download the file CIFAR10Net1.

Install it in a subdirectory called CIFAR10 under your $CNModelDir directory.
   

    <<CIFAR10\\Data.m
    <<CNNeuralLib.m

    CNRead["MNIST\\CIFAR10Net1"]

    CIFAR10Classify[TestImages[[1 ;; 24]], $CNCurrentModel]

    Partition[
      Transpose[{
        Map[Style[#,FontSize->35]&,CIFAR10Classify[TestImages[[1 ;; 24]], $CNCurrentModel]],
        Map[CNImage, TestImages[[1 ;; 24]]]}
      ], 8] // MatrixForm

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/CIFAR10Demo1.png)