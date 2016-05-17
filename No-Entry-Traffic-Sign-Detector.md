
Validation set consists of 10,226 positives and negatives each.

|Name|Cross Ent Loss|False Pos|False Neg|
|----|--------------|---------|---------|
|Detector 1|.0167   |37       |82       |
|Detector 2|.0164   |26       |76       |
|Detector 3|.0281   |74       |108      |
|Mean Det  |.0151   |24       |62       |

After prior adjustment from 0.5 to (1/301)

|Name      |False Pos|False Neg|
|----------|---------|---------|
|Detector 1|3        |1178     |
|Detector 2|2        |958      |
|Detector 3|2        |1781     |
|Mean Det  |0        |1736     |

Mean Det is the detector formed by taking the mean of the 3 detector probabilities (before prior adjustment).

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Descriptions.png)


Noentry sign on traffic scenes without no entry signs:

Detector1: 2
Detector2: 6
Detector3: 3


Strategy take mean of probabilities. Then apply the rescaler.

False negatives: 1736/10226
False positives: 0/10226

Localization strategy, detect using detector2 as it has lowest false negative rate. Then filter by using mean of the other 3 detectors and passing that mean through the prior adjuster.
