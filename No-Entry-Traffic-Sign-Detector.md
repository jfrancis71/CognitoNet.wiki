
#####NoEntryDetectorNet1

Validation Cross Entropy Loss: .0167

False negative rate = 82/10226

False positive rate = 37/10226

PostAdj

   False negative rate = 1178/10226

   False positive rate = 3/10226


#####NoEntryDetector2

Validation Cross Entropy Loss: .0164

False negative rate = 76/10226

False positive rate = 26/10226

PostAdj

   False negative rate = 958/10226

   False positive rate = 2/10226


#####NoEntryDetector3

Validation Cross Entropy Loss: .0281

False negative rate = 108/10226

False positive rate = 74/10226

PostAdj

   False negative rate = 1781/10226

   False positive rate = 2/10226




![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Descriptions.png)


Noentry sign on traffic scenes without no entry signs:

Detector1: 2
Detector2: 6
Detector3: 3


Strategy take mean of probabilities. Then apply the rescaler.

False negatives: 1736/10226
False positives: 0/10226

Localization strategy, detect using detector2 as it has lowest false negative rate. Then filter by using mean of the other 3 detectors and passing that mean through the prior adjuster.
