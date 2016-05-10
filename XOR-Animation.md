

    <<CNNeuralCore.m
    SeedRandom[1234];
    XORInit = {FullyConnected1DTo1DInit[2, 2], Logistic, 
      FullyConnected1DToScalarInit[2], Logistic};

    trainingSet = {{0, 0} -> 0, {0, 1} -> 1, {1, 0} -> 1, {1, 1} -> 0};
    ModelHistory = {};
    MyTrainedModel = CNTrainModel[XORInit, trainingSet, CNCrossEntropyLoss,
       {MaxEpoch -> 1200, LearningRate -> 1, 
        EpochMonitor :> AppendTo[ModelHistory, CurrentModel]}]


    NNEdge[edge_, val_] :=
       Style[edge, {Thickness[Abs[val]/100], If[val > 0, Red, Blue]}]

    PlotNeuron[net_, neuronF_] := ListDensityPlot[
       Partition[ neuronF[ CNForwardPropogateLayers[
          Flatten[Table[{x, y}, {y, 0, 1, .1}, {x, 0, 1, .1}], 1], net]], 
          10],
       {PlotRange -> {0, 1}, ColorFunction -> (Blend[{Blue, Red}, #1] &)}]

    VR[net_] := Function[{a, b}, Switch[b,
       1, {},
       2, {},
       3, PlotNeuron[net, #[[2, All, 1]] &],
       4, PlotNeuron[net, #[[2, All, 2]] &],
       5, PlotNeuron[net, #[[4, All]] &]]]


    gr[net_] := Show[
       Graph[{i1, i2,
          Property[h1, {VertexSize -> .6, 
             VertexShape -> PlotNeuron[net, #[[2, All, 1]] &]}],
          Property[h2, {VertexSize -> .6, 
             VertexShape -> PlotNeuron[net, #[[2, All, 2]] &]}],
          Property[o, {VertexSize -> 1.2, 
             VertexShape -> PlotNeuron[net, #[[4, All]] &]}]},
       {
       NNEdge[i1 -> h1, net[[1, 2, 1, 1]]], 
       NNEdge[i1 -> h2, net[[1, 2, 2, 1]]], 
       NNEdge[i2 -> h1, net[[1, 2, 1, 2]]], 
       NNEdge[i2 -> h2, net[[1, 2, 2, 2]]], 
       NNEdge[h1 -> o, net[[3, 2, 1]]],
       NNEdge[h2 -> o, net[[3, 2, 2]]]},

       VertexCoordinates -> {{0, 1}, {0, -1}, {1, 1}, {1, -1}, {2, 0}}], 
       ImageSize -> Large]

    movie = Table[{
    Show[ListDensityPlot[Table[0, {11}, {11}], ColorFunction -> (White &)],
    Graphics[{PointSize[.05],
       Red, Point[{1, 1}], Point[{11, 11}],
       Blue, Point[{1, 11}], Point[{11, 1}]}]],
       gr[ModelHistory[[t]]],
       ListPlot[TrainingHistory[[600 ;; t]]]
       }, {t, 600, 1199}];

    ListAnimate[movie]


#Reference

This visualization was partly inspired by some work from the TensorFlow community, Daniel Smilkov and Shan Carter, [TensorFlow Playground](http://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.58490&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification)