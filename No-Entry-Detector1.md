
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector1/Descriptions.png)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector1/History1.png)



TrainingHistory

{0.694219, 0.65057, 0.549901, 0.479348, 0.199327, 0.0407411, 
0.0133368, 0.00643394, 0.0047414, 0.00415878, 0.00317239, 0.0021477, 
0.00122617, 0.000831616}

ValidationHistory

0.694708, 0.680881, 0.628811, 0.591026, 0.448929, 0.0755914, 
0.0225343, 0.015574, 0.0129276, 0.0102818, 0.00937207, 0.0107178, 
0.0156637, 0.0254487}

We are taking model as the 4'th from the end, ie with cross entropy .00937207
which is "NoEntryNet2016-06-20 14" in history list.


    t = Table[
       ps = CNForwardPropogate[flP, models[[m]]];
       ns = CNForwardPropogate[flN, models[[m]]];
       {
        Mean[-Log[ps]], Mean[-Log[1 - ns]],
        Count[ps, x_ /; x > .5]/Length[ps],
        Count[ns, x_ /; x > .5],
        Count[CNPriorAdjustment[0.5, 1/300, ps], x_ /; x > .5]/Length[ps],
        Count[CNPriorAdjustment[0.5, 1/300, ns], x_ /; x > .5]
        }, {m, 1, Length[models]}]) // AbsoluteTiming

    t // MatrixForm // N
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector1/LogSumAnalysis.png)

Detector1 is taken from the 9'th model in this list.

Note, for the localization function, it is the maximum of the final layer convolution which is relevant.
Hence the below analysis:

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

    mt // N // MatrixForm

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector1/MaxAnalysis.png)
