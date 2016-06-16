|Name|False Pos|Detection Rate%|
|----|--------------|---------|
|Detector 1| 0      |20       |
|Detector 2| 0      |79       |

Detection rate is 100% - false negative rate.

Detection rate is measure using a CNPriorAdjustment of 1/300 and tested on all the positives in the NoEntry5 validation set.
False positive rate also uses a CNPriorAdjustment of 1/300 and tested on a 10,000 random subset of the negatives in the NoEntry5 validation set.

The first 3 detectors are 32*32 window detectors and we take the max of their outputs.