#What is this?  ![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Tutorial/dog.png)

Let's load in the CIFAR-10 dataset:

    <<CIFAR10\\Data.m
    Length[TrainingImages]
    Length[TestImages]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Tutorial/ans3.png)

We can verify that the image came from the 240'th example from the CIFAR-10 training set:

    TrainingImages[[240]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Tutorial/dog.png)

Let's load up CognitoNet:

    <<CNNeuralCore.m

and install a CIFAR-10 recognition model:

    CurrentModel = CNReadModel["CIFAR10\\CIFAR10Net1"];

But what actually is it?

    CNClassifyCategoricalModel[
       TrainingImages[[240]], CurrentModel, \
       CIFAR10CategoryIndexToTxtLabelMap]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Tutorial/ans1.png)

Aha. Now we know.

How confident are we?

    CNForwardPropogate[TrainingImages[[240]], CurrentModel]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Tutorial/ans2.png)

It's not easy to see what corresponds to what. Let's graph it and use the text labels (defined in CIFAR10\\Data.m)

    BarChart[CNForwardPropogate[TrainingImages[[240]], CurrentModel],
       ChartLabels -> CIFAR10CategoryIndexToTxtLabelMap]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Tutorial/ans4.png)
