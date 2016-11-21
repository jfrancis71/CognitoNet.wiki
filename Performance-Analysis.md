Let's take another look at examining performance analysis of these detectors.

We take the view that thresholding is better than trying to adjust the prior probabilities because on the conversion from the 64x64 model to 32x32 model if we haven't done retraining which we haven't then these are different models.

Also it is better to not use the movie data sets because they are correlated, for statistical reasoning it is better to just use the start frames where an assumption of independance is much more reasonable.

The negatives database comes from my Distractors database, and consists of 121,484 32x32 patches. The positives set comes from validation positives where I have taken the first frame in each movie sequence for 39 patches.

We set a threshold of .98 which seemed reasonable on inspection of the outputs of the detector from the positive examples. It seems reasonable and hopefully doesn't invalidate the following reasoning, but one has to start somewhere.

    neg2 = CNForwardPropogate[ patches[[1 ;; -1]], 
       CNConvertLogSumModelToConvolve[model2]][[All, 1, 1]];

    Count[pos2, x_ /; x < 0.98]
1

    Count[pos3, x_ /; x < 0.98]
2

    Count[neg2, x_ /; x >= 0.98]
3

    Count[neg3, x_ /; x >= 0.98]
1

p[misclassification] = p[misclassifiction|negative]*p[negative] + p[misclassification|positive]*p[positive]

p[misclassiciation|negative] = beta = Integrate[beta*p[beta|data], {beta,0,1}]
p[data|beta] = Binomial[data length,#misclassified] * beta#^misclassified * (1-beta)^(data length-#misclassified)
p[beta|data] = p[beta]*p[data|beta]/(Integrate[ p[data|beta]*p[beta], {beta,0,1}])

For Detector 2:
p[misclassification] = 0.0000329392 * 6272/6273 + 2/41 * 1/6273 = 0.0000407102

For Detector 3:
p[misclassification] = 0.0000164696 * 6272/6273 + 3/41 * 1/6273 = 0.0000281314

17.6% frame error rate (from detector 3)

Is there clear blue water between them?

Red is detector2, Green is detector 3

    Plot[{
       Binomial[39, 1]*\[Beta]^1 * (1 - \[Beta])^(39 - 1)/
       Integrate[
       Binomial[39, 1]*d\[Beta]^1 * (1 - d\[Beta])^(39 - 1), {d\[Beta], 
      0, 1}],
      Binomial[39, 2]*\[Beta]^2 * (1 - \[Beta])^(39 - 2)/
      Integrate[
      Binomial[39, 2]*d\[Beta]^2 * (1 - d\[Beta])^(39 - 2), {d\[Beta], 
      0, 1}]
      },
      {\[Beta], 0, .2}, PlotRange -> All, PlotStyle -> {Red, Green}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Comparisons/FalseNegative.png)

    n2 = NIntegrate[
       Binomial[121434, 3]*
       d\[Beta]^3 * (1 - d\[Beta])^(121434 - 3), {d\[Beta], 0, 1}]
    n3 = NIntegrate[
       Binomial[121434, 1]*
       d\[Beta]^1 * (1 - d\[Beta])^(121434 - 1), {d\[Beta], 0, 1}]
    Plot[{
       Binomial[121434, 3]*\[Beta]^3 * (1 - \[Beta])^(121434 - 3)/n2,
       Binomial[121434, 1]*\[Beta]^1 * (1 - \[Beta])^(121434 - 1)/n3
       },
       {\[Beta], 0, .0001}, PlotRange -> All, PlotStyle -> {Red, Green}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Comparisons/FalsePositive.png)

There is still substantial overlap on the estimates of the misclassification rate for both false positive and false negatives.