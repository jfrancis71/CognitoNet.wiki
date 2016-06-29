![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Descriptions2.png)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/History2.png)


TrainingHistory

{0.694288, 0.617078, 0.539294, 0.490696, 0.274506, 0.0690009, 
0.020632, 0.0101439, 0.0052827, 0.00293824}

ValidationHistory

{0.694965, 0.672333, 0.611356, 0.584956, 0.485099, 0.117731, 
0.0331229, 0.02764, 0.0266281, 0.028231}


Analyse the false negative and false positive rate respectively:

    fd1 = CNForwardPropogate[Flatten[validationPositives][[1 ;; -1]], 
      models[[-2]]];

    fd2 = CNForwardPropogate[Flatten[validationNegatives][[1 ;; -1]], 
       models[[-2]]];

    Count[CNPriorAdjustment[0.5, 1/300, fd1], x_ /; x > .5]/Length[fd1] // N

0.897341

    1/(Count[CNPriorAdjustment[0.5, 1/300, fd2], x_ /; x > .5]/
       Length[fd2]) // N

32564.

    (t = Table[
       ps = CNForwardPropogate[flP, models[[m]]];
       ns = CNForwardPropogate[flN, models[[m]]];
       {
        Mean[-Log[ps]], Mean[-Log[1 - ns]],
        Count[ps, x_ /; x > .5]/Length[ps],
        Count[ns, x_ /; x > .5],
        Count[CNPriorAdjustment[0.5, 1/300, ps], x_ /; x > .5]/Length[ps],
        Count[CNPriorAdjustment[0.5, 1/300, ns], x_ /; x > .5]
       }, {m, 1, Length[models]}]) // AbsoluteTiming

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/LogSumAnalysis.png)


We will be using this for localization, not for detection, so we need to replace the LogSumExp layer with the Max1D layer and verify statistics for this net.

    lognet = ReplacePart[models[[-2]], 13 -> Max1D];

    lfd1 = CNForwardPropogate[Flatten[validationPositives][[1 ;; -1]], 
      lognet];

    lfd2 = CNForwardPropogate[Flatten[validationNegatives][[1 ;; -1]], 
       lognet];

    Count[CNPriorAdjustment[0.5, 1/300, lfd1], x_ /; x > .5]/
       Length[lfd1] // N

0.880175

    1/(Count[CNPriorAdjustment[0.5, 1/300, lfd2], x_ /; x > .5]/
       Length[lfd2]) // N

32564.

maxmodels = Map[ReplacePart[#, 13 -> Max1D] &, models];

    (mt = Table[
       ps = CNForwardPropogate[flP, maxmodels[[m]]];
       ns = CNForwardPropogate[flN, maxmodels[[m]]];
       {
        Mean[-Log[ps]], Mean[-Log[1 - ns]],
        Count[ps, x_ /; x > .5]/Length[ps],
        Count[ns, x_ /; x > .5],
        Count[CNPriorAdjustment[0.5, 1/300, ps], x_ /; x > .5]/Length[ps],
        Count[CNPriorAdjustment[0.5, 1/300, ns], x_ /; x > .5]
        }, {m, 1, Length[models]}]) // AbsoluteTiming

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/MaxAnalysis.png)

An image of width 160 has approximately 1400 scale/location detectors, so at this false positive rate we would expect a false positive about every 20 frames. Our detection rate is about 88%.

    Extract[validationNegatives // Flatten, 
       Position[CNPriorAdjustment[0.5, 1/300, fd2], x_ /; x > .5]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/ExampleFalsePositives.png)

Let's explore the invariances of our detector using one of our validation examples:

    validationSet[[6, 1]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/Example6.png)

Let's explore the translation invariance of the detector.

    ListPlot3D[
       CNPriorAdjustment[0.5, 1/300, 
       Table[CNLogisticFn[
       Max[CNForwardPropogate[
       ImagePad[validationSet[[6, 1]], {{y, 0}, {0, x}}], 
       model[[1 ;; 11]]]]], {y, -4, +4, .5}, {x, -4, +4, .5}]]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/TranslationInvariance.png)

This is exhibiting reasonable translation invariance, it covers 8 pixels, and shouldn't need to be larger than that as it will be picked up by the next output cell in the output of the convolutional network.

Let's explore the scale invariance of the detector:

    CNPriorAdjustment[0.5, 1/300, 
       Table[CNLogisticFn[
       Max[CNForwardPropogate[
       ImageResize[ImagePad[validationSet[[6, 1]], a], 64], 
       model[[1 ;; 11]]]]], {a, -6, +6}]]

    13/64 // N
0.203125

    CNPriorAdjustment[0.5, 1/300, 
       Table[CNLogisticFn[
       Max[CNForwardPropogate[
       ImageResize[ImagePad[validationSet[[6, 1]], a], 64], 
       model[[1 ;; 11]]]]], {a, -6, +6}]] // ListPlot
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/ScaleInvariance.png)

This seems fairly invariant over a scale of +10 to -10% which we will need when downsampling the image to recognise objects at different scales.

Now turning to rotational invariance:

    Map[{#, CNPriorAdjustment[0.5, 1/300, 
       CNLogisticFn[Max[CNForwardPropogate[#, model[[1 ;; 11]]]]]]} &, 
       Table[ImageRotate[validationSet[[6, 1]], a], {a, -.4, +.4, .1}]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/RotationInvariance.png)