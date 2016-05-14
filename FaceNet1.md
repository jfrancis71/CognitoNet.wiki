#Face Detection

It is quite possible to train your own face detector. The neural network aspect of this is quite straightforward. The hard part is getting access to voluminous and high quality data, and then "cleaning" it to remove errors. This is quite tedious.

I used the FaceScrub database which has over 100,000 links to images of famous people. Unfortunately, due to copyright restrictions they do not distribute the images directly. The database contains links to the images, along with in each case a bounding box describing where the face is. You need to download those images and use the bounding box information to extract the face patches to train on. While the vast majority of those links are good, some links are dead, and in a very small number of cases it seems the bounding box is either incorrect, or the link has been replaced with a completely different picture. So you will need to "clean" your set of patches.

You also need a set of negative patches, ie patches which do not contain faces. I used my digital photograph collection, where each image is broken up into small patches (32 * 32). Naturally, even if the photograph contains people when broken up into small patches, the individual patches will not. However, it is still possible that someone was in the background at just the right distance so that they are in an image patch. So this negative dataset also needs to be "cleaned" to remove such instances. This negative data set was supplemented with the Caltech 101 database.

My approach was divided into two phases, the first doing manual cleaning to the FaceScrub dataset to remove patches that were not of faces. I then train the neural network. The second phase which I call "self cleaning" is where I used the neural network itself to identify suspect data and further clean this. This works quite well. The approach is to ask the neural net to look just at the positive examples of faces and ask it which of those was it least confident was a face. Then examine those and remove any incorrect patches. I then ask the neural net of which negative examples you have been given most look like a face. What is quite pleasing is that it often comes back with examples from the negative dataset which are indeed of faces. Effectively the computer has been told this is definitely not a face, and it is responding that in spite of that knowledge it still looks like one. It quite pleasing to see that it is correct, and the data is wrong. So these incorrect data examples must be cleaned.



    <<CNNeuralCore.m

    FaceScrubDir = $CNDataDir <> "FaceScrub"

    males = CNReadImagesFromDirectory[FaceScrubDir <> "\\ActorFaces\\*", 32];

    females = CNReadImagesFromDirectory[FaceScrubDir <> "\\ActressFaces\\*", 32];

    images=CNReadImagesFromDirectory["C:\\Users\\julian\\ImageDataSets\\Distractors\\*"];

    patches=Flatten[Map[ImagePartition[#,{32,32}]&,images],2];

    patchesWithoutFaces=Delete[patches,Map[{#}&,          {49634,48354,49762,7977,49179,64403,49115,49170,49154,49107,50179,49603,48395,65434,48587,48067,49355,62299,48315,51275,50611,64572,49651,50451,62100,78410,49803,68203,73265,50818,48226,50583,49507,49799,50291,49290,64259,50331,50770,63439,51170,8519,21211,48722,50162,48763,51307,49546,49719,51107,70726,49067,49099,50411,49562,9985,51283,48339,63271,20983,48331,66946,48555}]];

    RawTrainingImages=Join[males,females,patchesWithoutFaces];

    RawTrainingLabels=Join[ConstantArray[1,Length[males]+Length[females]],ConstantArray[0,Length[patchesWithoutFaces]]];

    TrainingSet = 
       RandomSample[
          MapThread[#1 -> #2 &, {RawTrainingImages, RawTrainingLabels}]];

    CurrentModel = {
       PadFilter[2], Convolve2DToFilterBankInit[32, 5], Tanh,
       MaxPoolingFilterBankToFilterBank,
       PadFilterBank[2], ConvolveFilterBankToFilterBankInit[32, 32, 5],Tanh,
       MaxPoolingFilterBankToFilterBank,
       PadFilterBank[2], ConvolveFilterBankToFilterBankInit[32, 64, 5],Tanh,
       MaxPoolingFilterBankToFilterBank,
       AdaptorFilterBankTo1D[64, 4, 4],
       FullyConnected1DToScalarInit[64*4*4],
       Logistic};

    CNMiniBatchTrainModel[CurrentModel, TrainingSet[[1 ;; 195000]], CNCrossEntropyLoss, {
       ValidationSet -> 
       TrainingSet[[195001 ;; -1]], MomentumDecay -> 0.9, MomentumType -> "Nesterov", 
       EpochMonitor :> CNCheckpoint["FaceDetection\\History\\FaceNet"]}]

Neural network layer structure:

    CNDescription[CurrentModel, trainingSet[[1, 1]]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet1/OutDescription.png)


#Results

    CNCrossEntropyLoss[CurrentModel, trainingSet[[195001 ;; -1]]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet1/Out1.png)

    trainingSet[[195001 ;; -1]] // Length

Let's look at the false negative rate (i.e. positives which are classified as negatives)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet1/Out2.png)

    positives = 
       Select[trainingSet[[195001 ;; -1]], #[[2]] == 1 &]; Length[positives]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet1/Out3.png)

    Count[CNForwardPropogate[positives[[All, 1]], CurrentModel], 
       x_ /; x < .5]

Let's look at the false positive rate (i.e. negatives which are classified as positives)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet1/Out4.png)

    negatives = 
       Select[trainingSet[[195001 ;; -1]], #[[2]] == 0 &]; Length[negatives]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet1/Out5.png)

    Count[CNForwardPropogate[negatives[[All, 1]], CurrentModel], 
       x_ /; x > .5]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/FaceNet1/Out6.png)



#Reference

[FaceScrub Database](http://vintage.winklerbros.net/facescrub.html)

H.-W. Ng, S. Winkler.
A data-driven approach to cleaning large face datasets.
(http://vintage.winklerbros.net/Publications/icip2014a.pdf)
Proc. IEEE International Conference on Image Processing (ICIP), Paris, France, Oct. 27-30, 2014.

L. Fei-Fei, R. Fergus and P. Perona. Learning generative visual models
from few training examples: an incremental Bayesian approach tested on
101 object categories. IEEE. CVPR 2004, Workshop on Generative-Model
Based Vision. 2004
(http://www.vision.caltech.edu/Image_Datasets/Caltech101/)