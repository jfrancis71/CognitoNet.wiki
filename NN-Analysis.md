For this experiment I have used the Logistic version of the traffic sign detector 2.

    lay1 = CNForwardPropogate[ patch, model[[1 ;; 4]]];
    lay2 = CNForwardPropogate[ patch, model[[1 ;; 8]]];
    lay3 = CNForwardPropogate[ patch, model[[1 ;; 10]]][[All, 1, 1]]
    lay4 = CNForwardPropogate[ patch, model[[1 ;; 11]]][[1, 1]]
    gw = CNGrad[model[[1 ;; 11]], {ImageData[patch]}, {{{1}}}, CNCrossEntropyLoss];
    {patch // Image, CNSalient[{{1}}, patch, model[[1 ;; 11]]] // Image}

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Analysis/SaliencyMap.png)

Last line (Salient line) is important as it does have a side effect (of setting the deltan variable recording the backpropogated delta's).

    maxF = (Table[
       Monitor[CNDream[
       model, {32, 32}, {5, t, 3, 3}, {Momentum -> 0.9, StepSize -> .01,
       MaxIterations -> 50}], 
       Show[updateStep[[1]] // Image, ImageSize -> Medium]];
       Show[updateStep[[1]] // Image, ImageSize -> Small], {t, 1, 16}])

In these neural layer sequences, the first line indicated neural activations, the second line indicates the gradient of that neuron for recognition, and the third line indicates what the neuron responds to.

    Table[Column[{Show[lay1[[f]] // Image, ImageSize -> 80], 
       Show[deltan[[4, 1, f]] // CNHeatMap, ImageSize -> 80], 
       Show[model[[1, 1, f, 2]] // CNHeatMap, ImageSize -> 80]}], {f, 1, 16}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Analysis/Layer1.png)

    Table[Column[{Show[lay2[[f]] // Image, ImageSize -> 80], 
       Show[deltan[[8, 1, f]] // CNHeatMap, ImageSize -> 80], 
       Show[ImageTake[maxF[[f]], {4, 18}, {4, 18}], 
       ImageSize -> 80]}], {f, 1, 16}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Analysis/Layer2.png)

It seems that neuron 10 was quite important for recognition. It seems to be looking for a bar with a dark blob above.


    Show[CNHeatMap[{lay3, deltan[[10, 1, All, 1, 1]]}], ImageSize -> 640]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Analysis/Layer3.png)

    lay4
9.81709
