#Arguments
CNCategoricalClassificationAccuracy[inputs,target labels,net,category map]

#Description
This assumes the network produces a categorical type output (like MNIST) and returns the percentage of examples that were classified correctly. The targets are labels, hence the need for the category map to convert from the category index to the 

#Examples

    <<CNNeuralCore.m
    CurrentModel = CNReadModel["MNIST\\LeNet1"];
    In[75]:= CNCategoricalClassificationAccuracy[TestSet[[1 ;; 1000]], 
       CurrentModel, MNISTCategoryIndexToLabelMap]

    Out[75]= 0.98


    In[7]:= CurrentModel = CNRead["CIFAR10\\CIFAR10Net1"]

    In[8]:= <<CIFAR10\\Data.m

    In[9]:= TestSet[[1;;10]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNClassificationPerformance/TestSetOut.png)

    In[9]:= CNCategoricalClassificationAccuracy[TestSet[[1 ;; 1000]], 
       CurrentModel, CIFAR10CategoryIndexToLabelMap]

    Out[9]= 0.751
