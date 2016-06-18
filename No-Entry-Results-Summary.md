We're looking for a detector with a (false negative) performance exceeding 90%. Assuming we want a false positive rate lower than 1 in every 10 frames, then the false positive rate of our detector will determine the maximum size of image we can work with.

For example, an image with width 160 corresponds to about 1400 individual scale/position detectors. So we can use an image of this size if our false positive error rate is less than 1 in every 14,000.

