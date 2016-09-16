
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector3/Descriptions.png)

I am going to assume the library has been initialised and the model and dataset loaded:

Here we are going to look at the penultimate layer of the neural net for positive and negative examples, and the 32 x 32 subpath which we will be examining is the one that gave the highest output response. This is so we aren't looking at the irrelevant 32 x 32 sub patch for the positive examples, but the one centered on the strongest response.

    pos = Select[validationSet[[1 ;; 200]], #[[2]] == 1 &][[All, 1]][[1 ;;
      50]];

    neg = Select[validationSet[[1 ;; 200]], #[[2]] == 0 &][[All, 1]][[1 ;;
      50]];

    outputPosNeurons = MapThread[
       (#1[[All, #2[[1, 1]], #2[[1, 2]]]]) &,
       {CNForwardPropogate[pos[[1 ;; 20]], model[[1 ;; 11]]],
       Map[Position[#, Max[#]] &, 
       CNForwardPropogate[pos[[1 ;; 20]], model[[1 ;; 12]]]]}];

    outputNegNeurons = MapThread[
      (#1[[All, #2[[1, 1]], #2[[1, 2]]]]) &,
      {CNForwardPropogate[neg[[1 ;; 20]], model[[1 ;; 11]]],
       Map[Position[#, Max[#]] &, 
        CNForwardPropogate[neg[[1 ;; 20]], model[[1 ;; 12]]]]}];

    outp = Join[{model[[12, 2, All, 1, 1]]}, outputPosNeurons, 
       outputNegNeurons];

    ArrayPlot[outp // Transpose, 
       ColorFunction -> (Blend[{Red, Black, Blue}, (# + 1)/2] &), 
       ColorFunctionScaling -> False]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector3/Analysis.png)


So, note the 1st column is just the actual weights in that layer, then the next 50 columns are the activation neutrons for 50 positive examples, followed by 50 negative examples.

It seems that there is some redundancy in what each neuron is coding for.


Here is a visualisation of layer 8 in this network:

    maxF = (Table[
       Monitor[CNDream[
       model, {32, 32}, {8, t, 3, 3}, {Momentum -> 0.9, StepSize -> .01,
       MaxIterations -> 50}], 
       Show[updateStep[[1]] // Image, ImageSize -> Medium]];
       Show[updateStep[[1]] // Image, ImageSize -> Small], {t, 1, 16}])

Below is a bit of a hack because the CNDream function only maximises a neuron not minimise it,
so we are appending a layer which just negates the neuron activity.

    revModel = 
       Append[model[[1 ;; 8]], 
       ConvolveFilterBankToFilterBank[
       Table[ConvolveFilterBankTo2D[0, 
       Table[-Boole[f1 == z1], {f1, 1, 16}, {1}, {1}]], {z1, 1, 16}]]];

    minF = (Table[
       Monitor[CNDream[
        revModel, {32, 32}, {9, t, 3, 3}, {Momentum -> 0.9, 
        StepSize -> .01, MaxIterations -> 50}], 
        Show[updateStep[[1]] // Image, ImageSize -> Medium]]; 
        Show[updateStep[[1]] // Image, ImageSize -> Small], {t, 1, 16}])

    {Table[r, {r, 1, 16}], minF, maxF} // Transpose

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector3/AnalysisLayer8.png)


Let's have a look at the distribution of weights:

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector3/WeightDistributions.png)

The weight distribution looks distinctly non gaussian.