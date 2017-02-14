    <<CNNeuralCore.m
    CurrentModel = CNReadModel["CIFAR10\\CIFAR10Net1"];
    <<CIFAR10\\Data.m
    testImage = TrainingImages[[40001]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out1.png)


What images are closest to this car in pixel space (within that block of 100 images)?

    Nearest[TrainingImages[[40002 ;; 40100]], TrainingImages[[40001]], 10,
       DistanceFunction -> (EuclideanDistance[ImageData[#1]//Flatten, ImageData[#2]//Flatten] &)]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out2.png)


What images are closest to this car, using the space defined by the 17'th layer of the CIFAR10 neural network? This is the layer just before we collapse down to the 10 categories, and for each example will be a vector of 1024 real elements.

    Nearest[TrainingImages[[40002 ;; 40100]], TrainingImages[[40001]], 10,
       DistanceFunction -> (EuclideanDistance[
          CNForwardPropogate[#1, CurrentModel[[1 ;; 17]]], 
          CNForwardPropogate[#2, CurrentModel[[1 ;; 17]]]] &)]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out3.png)

Notice how it looks a lot more car-like.

Perhaps if you were interested in searching for similar images, using this space would be better.

You can see how the images are distributed across the pixel and neural net spaces in a bubble chart:

    BubbleChart[{
          Map[EuclideanDistance[testImage // ImageData // Flatten, # // ImageData // Flatten] &, 
             TrainingImages[[40002 ;; 40100]]],
          Map[EuclideanDistance[
                CNForwardPropogate[testImage, CurrentModel[[1 ;; 17]]], 
                CNForwardPropogate[#, CurrentModel[[1 ;; 17]]]] &, 
             TrainingImages[[40002 ;; 40100]]],
          ConstantArray[1, 99]
       } // Transpose,
       ChartElements -> TrainingImages[[40002 ;; 40100]],
       FrameLabel -> {"Pixel Space", "Neural Net Space"}
    ]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out4.png)

We can use this 1024-space to connect images together. We can define two images as neighbors if one of the images is closest to the other image in this 1024-space.

    neuralSpace = 
       CNForwardPropogate[TrainingImages[[40001 ;; 40100]], 
          CurrentModel[[1 ;; 17]]]; neuralSpace // Dimensions

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out5.png)


    picSpace = 
       TrainingImages[[40001 ;; 40100]]; picSpace[[1 ;; 3]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out6.png)


    GraphPlot[Table[
          idx -> Nearest[neuralSpace -> Array[# &, 100], neuralSpace[[idx]], 2][[2]],
          {idx, 1, 100}],
       VertexRenderingFunction -> (Inset[picSpace[[#2]], #, Center, .8] &)
    ]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out7.png)

Notice it looks as if many of the images are clustering in a semantic sense. Look at the two trucks in the middle top, one red and the other yellow. Notice they are connected even though the images have little in the way of color similarity.

We can also look at the cosine distance between the row vectors that comprise the final output class layer:

    edge = Flatten[
       Table[CIFAR10CategoryIndexToTxtLabelMap[[u + 1]] <-> 
       CIFAR10CategoryIndexToTxtLabelMap[[v + 1]], {u, 0, 8}, {v, u + 1, 
       9}]]
    weight = Flatten[
       Table[CosineDistance[model[[18, 2, u + 1]], 
       model[[18, 2, v + 1]]]^3, {u, 0, 8}, {v, u + 1, 9}]];
    g = Graph[edge, EdgeWeight -> weight, VertexLabels -> Automatic, 
       GraphLayout -> {"SpringElectricalEmbedding", 
       "EdgeWeighted" -> True}]
    HighlightGraph[g, FindSpanningTree[g], GraphHighlightStyle -> "Thick"]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/playground/Out1.png)

#Reference

ImageNet Classification with Deep Convolutional Neural Networks, 
Krizhevsky, Sutskever, Hinton. See Section 6.
(https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf)