    maxF = (Table[
       Monitor[CNDream[
       model, {32, 32}, {5, t, 3, 3}, {Momentum -> 0.9, StepSize -> .01,
       MaxIterations -> 50}], 
       Show[updateStep[[1]] // Image, ImageSize -> Medium]];
       Show[updateStep[[1]] // Image, ImageSize -> Small], {t, 1, 16}])

Below is a bit of a hack because the CNDream function only maximises a neuron not minimise it,
so we are appending a layer which just negates the neuron activity.

    revModel = 
       Append[model[[1 ;; 5]], 
       ConvolveFilterBankToFilterBank[
       Table[ConvolveFilterBankTo2D[0, 
       Table[-Boole[f1 == z1], {f1, 1, 16}, {1}, {1}]], {z1, 1, 16}]]];

    minF = (Table[
       Monitor[CNDream[
       revModel, {32, 32}, {6, t, 3, 3}, {Momentum -> 0.9, 
       StepSize -> .01, MaxIterations -> 50}], 
       Show[updateStep[[1]] // Image, ImageSize -> Medium]];
       Show[updateStep[[1]] // Image, ImageSize -> Small], {t, 1, 16}])

    {Table[r, {r, 1, 16}], minF, maxF} // Transpose

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector3/AnalysisLayer5.png)

Let's have a look at the distribution of weights:


![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector3/WeightsLayer5.png)

The weight distribution looks distinctly non gaussian.