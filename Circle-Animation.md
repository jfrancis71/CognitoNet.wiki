    <<CNNeuralCore.m
    SeedRandom[1234];
    CircleInit = {FullyConnected1DTo1DInit[2, 4], Logistic, 
       FullyConnected1DToScalarInit[4], Logistic};

    trainingData = Table[2*({Random[], Random[]} - {.5, .5}), {200}];

    trainingSet = Map[# -> 1 - UnitStep[Norm[#] - .75] &, trainingData];

    ShowTrainingData = 
       Graphics[{PointSize[.05], Yellow, 
          Map[Point, Select[trainingSet, #[[2]] == 1 &][[All, 1]]],
             Orange, Map[Point, Select[trainingSet, #[[2]] == 0 &][[All, 1]]]}]


![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Playpen/Graph Visualizations/CircleOut1.png)


    ModelHistory = {};
    CNTrainModel[CircleInit, trainingSet, CNCrossEntropyLoss, {MaxEpoch ->
       3500, LearningRate -> 1, 
       EpochMonitor :> AppendTo[ModelHistory, CurrentModel]}]


![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Playpen/Graph Visualizations/CircleOut2.png)


    NNEdge[edge_, val_] := 
       Style[edge, {Thickness[Abs[val]/100], If[val > 0, Red, Blue]}]

    PlotNeuron[net_, neuronF_] := 
       ListDensityPlot[
          Partition[
             neuronF[CNForwardPropogateLayers[
             Flatten[Table[{x, y}, {y, -1, 1, .1}, {x, -1, 1, .1}], 1], net]],
             21], {PlotRange -> {0, 1}, DataRange -> {{-1, +1}, {-1, +1}}, 
          ColorFunction -> (Blend[{Blue, Red}, #1] &)}]


    gr[net_] := Show[Graph[{i1, i2,
       Property[
          h1, {VertexSize -> .6, 
          VertexShape -> PlotNeuron[net, #[[2, All, 1]] &]}],
       Property[
          h2, {VertexSize -> .6, 
          VertexShape -> PlotNeuron[net, #[[2, All, 2]] &]}],
       Property[
          h3, {VertexSize -> .6, 
          VertexShape -> PlotNeuron[net, #[[2, All, 3]] &]}],
       Property[
          h4, {VertexSize -> .6, 
          VertexShape -> PlotNeuron[net, #[[2, All, 4]] &]}],
       Property[
          o, {VertexSize -> 1.2, 
          VertexShape -> 
             Show[PlotNeuron[net, #[[4, All]] &], ShowTrainingData]}]},
    {NNEdge[i1 -> h1, net[[1, 2, 1, 1]]],
     NNEdge[i1 -> h2, net[[1, 2, 2, 1]]],
     NNEdge[i1 -> h3, net[[1, 2, 3, 1]]],
     NNEdge[i1 -> h4, net[[1, 2, 4, 1]]],
     NNEdge[i2 -> h1, net[[1, 2, 1, 2]]],
     NNEdge[i2 -> h2, net[[1, 2, 2, 2]]],
     NNEdge[i2 -> h3, net[[1, 2, 3, 2]]],
     NNEdge[i2 -> h4, net[[1, 2, 4, 2]]],
     NNEdge[h1 -> o, net[[3, 2, 1]]],
     NNEdge[h2 -> o, net[[3, 2, 2]]],
     NNEdge[h3 -> o, net[[3, 2, 3]]],
     NNEdge[h4 -> o, net[[3, 2, 4]]]
    },
    VertexCoordinates -> {
     {0, 1}, {0, -1},
     {1, 1.5}, {1, .5}, {1, -.5}, {1, -1.5},
     {2, 0}}], ImageSize -> Large]

    movie = Table[{Show[
       ListDensityPlot[Table[0, {11}, {11}], ColorFunction -> (White &),
          PlotRange -> {-1, 1}, DataRange -> {{-1, +1}, {-1, +1}}],
           ShowTrainingData], gr[ModelHistory[[t]]], 
       ListPlot[TrainingHistory[[1 ;; t]]]}, {t, 1, 3500}];

    ListAnimate[movie]

[YouTube Circle Animation](https://www.youtube.com/watch?v=u2Nx7UkcCIc)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Playpen/Graph Visualizations/CircleOut3.png)

#Reference

This visualization was partly inspired by some work from the TensorFlow community, Daniel Smilkov and Shan Carter, [TensorFlow Playground](http://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.58490&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification)