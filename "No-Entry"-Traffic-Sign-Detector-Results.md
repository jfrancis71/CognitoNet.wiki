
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


Noentry sign on traffic scenes without no entry signs: (ie false positive rate on street scenes)

Detector1: 2

Detector2: 6

Detector3: 3


Let's try taking the mean of the output of these 3 detectors. Then apply probability rescaling:

False negatives: 1736/10226

False positives: 0/10226

This was the detector used in:
[YouTube](https://www.youtube.com/watch?v=fz5h-RDwTTs)