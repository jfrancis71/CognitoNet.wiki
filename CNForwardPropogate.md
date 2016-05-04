#Arguments
CNForwardPropogate[ inputs, network ]

CNForwardPropogate[ image, network ]

CNForwardPropogate[ image_List, network ]


#Description
Runs the Forward Propogation algorithm on the inputs through the network and returns the output.

inputs should be shaped appropriately to the input layer of the neural network, eg. if the first layer of network is a fully connected layer with 24 inputs and 30 outputs and you had 15 example inputs, then inputs would be a machine array of shape 15 * 24. If the network had a single layer you would expect an output of shape 15*30. If the network has more than one layer then the output will depend on those subsequent layers, although the first index of the output would always have 15 entries in it, corresponding to each of the input examples.

#Example

    <<CNNeuralCore.m
    <<MNIST\\Data.m
    CurrentModel = CNReadModel["MNIST\\LeNet1"];
    {TestImages[[1]],
     BarChart[CNForwardPropogate[TestImages[[1]], CurrentModel], 
        ChartLabels -> MNISTCategoryIndexToLabelMap]}
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNForwardPropogate/Example1.png)
