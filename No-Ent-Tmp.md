#No Entry Training

The primary objective of this experiment was to see whether it is possible to localize a traffic sign within an image. There are numerous ways of analyzing the performance of a detector, the cross entropy, the false positive and false negative rates via the F1 ratio, the 64 x 64 original detector, or the 32 x 32 subwindow which we will actually be using, and also the resolution chosen. These factors trade off against one another and need not be consistent.

To make analysis tractable we will adopt the following methodology. We will assume that the best detector is the detector with the best validation cross entropy. We tune the resulting detector so it has a false negative rate of about 90%. We will assume input images are of size 320*320, and then our final metric will be the false positive rate/frame.

##Results

