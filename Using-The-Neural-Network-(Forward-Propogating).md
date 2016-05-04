
# Forward Propogating

You can forward propogate the inputs through to the outputs in the neural network by calling:

    CNForwardPropogate[inputs,network]

The network can be any valid neural network data structure, but might typically be set to CurrentModel.

It is important to bear in mind the distinction between the concept of a layer specification as defined in the network definition which is effectively an instruction on how to construct neuron activation outputs from neuron activation inputs from the concept of a neuron activation layer which is the specific neuron activation outputs applied to a specific set of neuron activation inputs. It is the latter which the forward propogation algorithm computes.

The inputs is assumed to be an array of shape N * (shape of input) where N is the number of examples.
For example the input for MNIST might be a machine precision array of type 100 * 28 * 28. The number of inputs (100)
can be altered, but the 28 * 28 is assumed fixed for this particular network.

This is a general principle for all the the layers. Every layer will be indexed at the top level by the number of input examples. The subsequent shape will depend on the particular layer type.

CIFAR-10 inputs look like an array of 100 * 3 * 32 * 32, where 100 would be the number of examples. There are 3 color channels, and the size of each input color channel is 32 * 32. Below TestImages is defined in the CIFAR10\\Data.m package and has 10,000 examples, but we just pass in the 207'th test image.

Note that the 1st input to CNForwardPropogate is always a list of examples even if you are interested in only one image, in which case the 1st argument would be {example image}.

    <<CIFAR10\\Data.m
    <<CNNeuralCore.m
    CurrentModel = CNReadModel["CIFAR10\\CIFAR10Net1"];
    CIFAR10CategoryIndexToTxtLabelMap


![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out1.png)

    CNForwardPropogate[TestImages[[207]], CurrentModel]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out2.png)


    {TestImages[[207]], 
       BarChart[CNForwardPropogate[TestImages[[207]], CurrentModel], 
          ChartLabels -> CIFAR10CategoryIndexToTxtLabelMap]}

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out3.png)


    CNDescription[CurrentModel]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out4.png)

    fd1 = CNForwardPropogate[ TestImages[[207 ;; 207]], 
       CurrentModel[[1 ;; 12]]]; fd1 // Dimensions

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out5.png)

    Partition[Map[Image, fd1[[1]]][[1 ;; 16]], 4] // MatrixForm

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out6.png)


    fd2 = CNForwardPropogate[ fd1, 
       CurrentModel[[13 ;; -1]] ]; fd2 // Dimensions

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out7.png)


    fd2 == CNForwardPropogate[ TestImages[[207 ;; 207]], CurrentModel ]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Overview/Using%20The%20Neural%20Network/Out8.png)


The output is the output appropriate to the neural network. For example MNIST and CIFAR-10 outputs look like 100 * 10, assuming there were 100 inputs. These examples use a 1ofK code. So for example a value of 0.7 at position [[23,7]] in the output indicates there is a 70% probability of category 7 for input example 23.

The binary classification neural nets would typically have an output structure 100*1 where the one is indicating only a single neuron in the output layer and represents the probability that the input belongs to that class. This situation would be typical of a neural network whose final layer was a Logistic layer.

Note it is not necessary to forward propogate all the way through the network in one call. The network is modular, and you can split the forward propogation into two phases. This can be useful to inspect intermediate layers in the net. Below we forward propogate up to and including layer 12, have a look at the 1'st 16 filters in that layer (run on test example 207) and then continue the forward propogation to the final layer. We verify that the result is indeed the same as a single forward propogation call.

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/ForwardPropDemo2.png)

# Classification

    CNClassifyCategorical[inputs,network]

The function assumes the network is a classification type of network with a 1ofK type output representation.
It will classify each input example according to which category it is most likely to fall into. Note the caller will have to produce the appropriate labelling for each output. For example category 4 for MNIST corresponds to recognising the digit 3 (the first category is the digit 0). For CIFAR-10 it may be appropriate to map the category label output into a textual output.

    In[22]:= CNClassifyCategoricalModel[
       TestImages[[207]], CurrentModel, CIFAR10CategoryIndexToTxtLabelMap]

    Out[22]= "airplane"

    In[23]:= CNClassifyCategoricalModel[
       TestImages[[207;;208]], CurrentModel, CIFAR10CategoryIndexToTxtLabelMap]

    Out[24]= {"airplane","dog"}