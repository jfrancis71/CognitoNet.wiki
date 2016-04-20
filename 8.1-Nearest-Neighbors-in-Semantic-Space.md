    << CNNeuralCore.m
    CNReadModel["CIFAR10\\CIFAR10Net1"]
    << CIFAR10\\Data.m
    (testImage = TrainingImages[[40001]]) // CNColImage
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out1.png)


What images are closest to this car in pixel space (within that block of 100 images)?

    Map[CNColImage, 
       Nearest[TrainingImages[[40002 ;; 40100]], TrainingImages[[40001]], 10,
          DistanceFunction -> (EuclideanDistance[#1//Flatten, #2//Flatten] &)]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out2.png)


What images are closest to this car, using the space defined by the 17'th layer of the CIFAR10 neural network? This is the layer just before we collapse down to the 10 categories, and for each example will be a vector of 1024 real elements.

    Map[CNColImage, 
       Nearest[TrainingImages[[40002 ;; 40100]], TrainingImages[[40001]], 10,
          DistanceFunction -> (EuclideanDistance[
             CNForwardPropogate[{#1}, CurrentModel[[1 ;; 17]]][[1]], 
             CNForwardPropogate[{#2}, CurrentModel[[1 ;; 17]]][[1]]] &)]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out3.png)

Notice how it looks a lot more car-like.

Perhaps if you were interested in searching for similar images, using this space would be better.

You can see how the images are distributed across the pixel and neural net spaces in a bubble chart:

    BubbleChart[{
          Map[EuclideanDistance[testImage // Flatten, # // Flatten] &, 
             TrainingImages[[40002 ;; 40100]]],
          Map[EuclideanDistance[
                CNForwardPropogate[{testImage}, CurrentModel[[1 ;; 17]]][[1]], 
                CNForwardPropogate[{#}, CurrentModel[[1 ;; 17]]][[1]]] &, 
             TrainingImages[[40002 ;; 40100]]],
          ConstantArray[1, 99]
       } // Transpose,
       ChartElements -> Map[CNColImage, TrainingImages[[40002 ;; 40100]]],
       FrameLabel -> {"Pixel Space", "Neural Net Space"}
    ]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out4.png)

We can use this 1024-space to connect images together. We can define two images as neighbors if one of the images is closest to the other image in this 1024-space.

    neuralSpace = 
       CNForwardPropogate[TrainingImages[[40001 ;; 40100]], 
          CurrentModel[[1 ;; 17]]]; neuralSpace // Dimensions

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out5.png)


    picSpace = 
       Map[CNColImage, TrainingImages[[40001 ;; 40100]]]; picSpace[[1 ;; 3]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out6.png)


    GraphPlot[Table[
          idx -> Nearest[neuralSpace -> Array[# &, 100], neuralSpace[[idx]], 2][[2]],
          {idx, 1, 100}],
       VertexRenderingFunction -> (Inset[picSpace[[#2]], #, Center, .8] &)
    ]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/8.1.Out7.png)

Notice it looks as if many of the images are clustering in a semantic sense.