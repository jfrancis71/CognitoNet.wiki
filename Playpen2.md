<<CNNeuralCore.m
XORInit = {
  FullyConnected1DTo1DInit[2, 2],
  Logistic,
  FullyConnected1DToScalarInit[2],
  Logistic};

trainingSet = { {0, 0} -> 0, {0, 1} -> 1, {1, 0} -> 1, {1, 1} -> 0 };

MyTrainedModel = 
   CNTrainModel[ XORInit, trainingSet, 
   CNCrossEntropyLoss, {MaxEpoch -> 2500, LearningRate -> 1}]

visualise[model_] := Graph[
  {i1, i2, h1, h2, o},
  {
   Style[i1 -> h1, Hue[model[[1, 2, 1, 1]]]],
   Style[i1 -> h2, Hue[model[[1, 2, 2, 1]]]],
   Style[i2 -> h1, Hue[model[[1, 2, 1, 2]]]],
   Style[i2 -> h2, Hue[model[[1, 2, 2, 2]]]],
   Style[h1 -> o, Hue[model[[3, 2, 1]]]],
   Style[h2 -> o, Hue[model[[3, 2, 2]]]]},
  VertexCoordinates -> {{0, 1}, {0, -1}, {1, 1}, {1, -1}, {2, 0}}]

ModelHistory[[All, 1, 2, 1, 1]] // ListPlot

ListAnimate[Table[visualise[ModelHistory[[t]]], {t, 200, 700}]]