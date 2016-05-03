
1.  Download and install the CIFAR-10 data set.
    It is currently available from https://www.cs.toronto.edu/~kriz/cifar.html
    you need the CIFAR-10 binary C version.
    There are 6 files ending in .bin. Each of these should be downloaded and uncompressed into the $CNDataDir/CIFAR10directory.

    Partition\[
      Transpose\[{
        Map[Style[#, FontSize -> 15] &,
           CNClassifyCategoricalModel\[TestImages\[\[1 ;; 24\]\], CurrentModel, CIFAR10CategoryIndexToTxtLabelMap\]\],
        TestImages\[\[1 ;; 24\]\]
        }
      ], 8] // MatrixForm

2. Download and install a pretrained CIFAR-10 model.
   Go to <https://sites.google.com/site/julianwfrancis/cognitonet-pretrained-models>
   and download the file CIFAR10Net1.
   Install it in a subdirectory called CIFAR10 under your $CNModelDir directory.
   
3. Example Code

Let's classify some of the CIFAR code:

    <<CIFAR10\\\\Data.m

    <<CNNeuralCore.m
   
    CurrentModel = CNReadModel["CIFAR10\\CIFAR10Net1"];

    Partition[
      Transpose[{
        Map[Style[#, FontSize -> 15] &,
           CNClassifyCategoricalModel[TestImages[[1 ;; 24]], CurrentModel, CIFAR10CategoryIndexToTxtLabelMap]],
        TestImages[[1 ;; 24]]
        }
      ], 8] // MatrixForm

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/CIFAR-10-Example/CIFAR10Demo1.png)

It makes a few mistakes, especially on the first line, but overall it has classified about 75% of the images correctly, which is about in line with the validation performance. Note those test images were not available during training.

If we have a look at the second test image which was classified as an automobile, we can see that the ship was its second best guess:

    TestImages[[2]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/CIFAR-10-Example/CIFAR10Demo2.png)

    BarChart[CNForwardPropogate[TestImages[[2]], CurrentModel], 
       ChartLabels -> CIFAR10CategoryIndexToTxtLabelMap]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/CIFAR-10-Example/CIFAR10Demo3.png)

#Reference
Krizhevsky, Alex, 2009, Learning Multiple Layers of Features from Tiny Images. https://www.cs.toronto.edu/~kriz/learning-features-2009-TR.pdf