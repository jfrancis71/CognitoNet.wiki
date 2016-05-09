

    <<CNNeuralCore.m
    XORInit = {FullyConnected1DTo1DInit[2, 2], Logistic, 
      FullyConnected1DToScalarInit[2], Logistic};

    trainingSet = {{0, 0} -> 0, {0, 1} -> 1, {1, 0} -> 1, {1, 1} -> 0};
    ModelHistory = {};
    MyTrainedModel = 
    CNTrainModel[XORInit, trainingSet, 
    CNCrossEntropyLoss, {MaxEpoch -> 10000, LearningRate -> 1, 
    EpochMonitor :> AppendTo[ModelHistory, CurrentModel]}]


    NNEdge[edge_, val_] := Style[edge, If[val > 0, Red, Blue]]

    PlotNeuron[net_, neuronF_] :=
       ListDensityPlot[
          Partition[
             neuronF[CNForwardPropogateLayers[
                Flatten[Table[{x, y}, {y, 0, 1, .1}, {x, 0, 1, .1}], 1], net]], 
             10]]


    VR[net_] := Function[{a, b}, Switch[b,
       1, {},
       2, {},
       3, PlotNeuron[net, #[[2, All, 1]] &],
       4, PlotNeuron[net, #[[2, All, 2]] &],
       5, PlotNeuron[net, #[[4, All]] &]]]


    gr[net_] := Graph[{
       i1, i2,
       Property[
          h1, {VertexSize -> 1.6, 
          VertexShape -> PlotNeuron[net, #[[2, All, 1]] &]}],
       Property[
          h2, {VertexSize -> 1.6, 
          VertexShape -> PlotNeuron[net, #[[2, All, 2]] &]}],
       Property[
          o, {VertexSize -> 1.6, 
          VertexShape -> PlotNeuron[net, #[[4, All]] &]}]}, {
       NNEdge[i1 -> h1, net[[1, 2, 1, 1]]],
       NNEdge[i1 -> h2, net[[1, 2, 2, 1]]],
       NNEdge[i2 -> h1, net[[1, 2, 1, 2]]],
       NNEdge[i2 -> h2, net[[1, 2, 2, 2]]],
       NNEdge[h1 -> o, net[[3, 2, 1]]],
       NNEdge[h2 -> o, net[[3, 2, 2]]]},
       VertexCoordinates -> {{0, 1}, {0, -1}, {1, 1}, {1, -1}, {2, 0}}]

    movie = Table[{gr[ModelHistory[[t]]],
       ListPlot[TrainingHistory[[2000 ;; t]]]
       }, {t, 2000, 3000}];

    ListAnimate[movie]