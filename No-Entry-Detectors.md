* [Detector1](https://github.com/jfrancis71/CognitoNet/wiki/No-Entry-Detector1)

* [Detector2](https://github.com/jfrancis71/CognitoNet/wiki/No-Entry-Detector2)


For detector1:
An image of width 160 has approximately 1400 scale/location detectors, so at that false positive rate we would expect a false positive about every 6 frames. Our detection rate is about 88%.

For detector2:
An image of width 160 has approximately 1400 scale/location detectors, so at that false positive rate we would expect a false positive about every 20 frames. Our detection rate is about 88%.

Note there is a discrepancy between the post and prior adjustment false positive rates. The above analysis is on a post adjustment basis, but if you use the original prior, the ordering as to which is the better detector is reversed. This may be because our false positive estimates are noisy, possibly because the false positive validation set is quite small in relation to what is required (only 60,000 examples) and in addition they are likely to be correlated as well.

Note in practice detector1 performed surprisingly well (at a resolution of 640 width):

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector1/Demo.jpg)

Performance was as follows:

|Name                |False Positives|False Negatives|Total|
|--------------------|---------------|---------------|-----|
|Detector 1          |2              |3              |5    |
|Detector 2          |3              |5              |8    |
|Detector 2*         |5              |1              |6    |
|Mean of above       |2              |4              |6    | 

Detector2* refers to detector2 with 2 extra training runs in the model history (ie. NoEntryNet2016-06-29 13).

