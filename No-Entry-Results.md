#No Entry Training

The primary objective of this experiment was to see whether it is possible to localize a traffic sign within an image. There are numerous ways of analyzing the performance of a detector, the cross entropy, the false positive and false negative rates via the F1 ratio, the 64 x 64 original detector, or the 32 x 32 subwindow which we will actually be using, and also the resolution chosen. These factors trade off against one another and need not be consistent.

To make analysis tractable we will adopt the following methodology. We will assume that the best detector is the detector with the best validation cross entropy. We tune the resulting detector so it has a false negative rate of about 90%. We will assume input images are of size 320*320, and then our final metric will be the false positive rate/frame.

##Results

|Name|Cross Ent Loss
|----|--------------
|[Detector Linear](https://github.com/jfrancis71/CognitoNet/wiki/No-Entry-DetectorLinear)|.4408
|[Detector 1](https://github.com/jfrancis71/CognitoNet/wiki/No-Entry-Detector1)|.0234
|[Detector 2](https://github.com/jfrancis71/CognitoNet/wiki/No-Entry-Detector2)|.0091   
|[Detector 3](https://github.com/jfrancis71/CognitoNet/wiki/No-Entry-Detector3)|.0082  

On this basis we will select Detector 3 as the winning detector. I have calculated the T-stat for this (against Detector2) as about .05 which is really very weak, so this selection is really very tentative.

A threshold setting of .997 achieves 89% recognition rate on the validation set with 1 false positive out of 2971 negatives. In addition this was also tested on a larger version of the negatives database and achieved 4 false negatives out of 73,768.

The horizontal image with a width of 320 has 6273 recognition sub windows, so we would expect an error rate/frame of 0.34 or 1 in every 3 frames.

See [Invariances](https://github.com/jfrancis71/CognitoNet/wiki/No-Entry-Invariances) page to discover learned invariances.

##Conclusion

The system works well enough to provide a convincing demonstration. It is probably not quite up to industrial strength standard which would presumably require more data.

The technique of using video as the training set appears quite successful. Incidentally in a different experiment, synthetic data was generated to provide translation and scale invariances. However this did not improve performance, presumably because it was already learning this through the video sequences. Incidentally, the use of video data may be better. The reason being is that although it is fairly easy to model synthetic translations by several pixels, modelling sub pixel translations is more subtle.

These experiments seem to validate the approach of enclosing our 32 x 32 patch inside a 64 x 64 patch. This was done because in practice it is very difficult to ensure that the object is always entirely enclosed within the extraction window, and this technique gives us a little robustness to this error.

It is the availability of data as opposed to compute power/memory which seems to be the limiting factor.

##Other Experiments

I also tried to use the Logistic function which performed poorly with very slow convergence. The ReLU function bizarrely gave poor performance and very different results between the training and validation sets. Additionally I tried a softer version of the Max pooling function, this failed as on initialisation many inputs to this Max layer are similar, but on backpropogation this gives rise to a very small gradient, making training ineffective.