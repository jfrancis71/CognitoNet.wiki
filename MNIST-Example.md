
1.  Download and install the MNIST data set.
    It is currently available from http://yann.lecun.com/exdb/mnist/
    There are 4 files ending in -ubyte. Each of these should be downloaded and uncompressed into the $CNDataDir/MNIST directory.

2. Download and install a pretrained MNIST model.
   Go to <https://sites.google.com/site/julianwfrancis/cognitonet-pretrained-models>
   and download the file LeNet1.
   Install it in a subdirectory called MNIST under your $CNModelDir directory.
   
3. Example code:

```
<<MNIST\\Data.m
<<CNNeuralCore.m

CNReadModel["MNIST\\LeNet1"]

CNClassify[TestImages[[1 ;; 24]], CurrentModel, MNISTCategoryIndexToLabelMap]
```

{7, 2, 1, 0, 4, 1, 4, 9, 5, 9, 0, 6, 9, 0, 1, 5, 9, 7, 8, 4, 9, 6, 6,
  5}

OK, so those are the predicted outputs from the neural net classifier. Let's visualize them against the digit images:

    Partition[
      Transpose[{
        Map[Style[#,FontSize->35]&,
           CNClassify[TestImages[[1 ;; 24]], CurrentModel, MNISTCategoryIndexToLabelMap]],
        TestImages[[1 ;; 24]]}
      ], 8] // MatrixForm

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/MNIST-Example/MNISTDemo1.png)
Note the 3 and 8 were confused in the sixth from last example.

Let's look more carefully at this test example 19, and instead of asking for a hard classification, we will ask for the probability distribution over the possible categories:

    GraphicsRow[{
       TestImages[[19]],
       TestLabels[[19]],
       BarChart[CNForwardPropogate[TestImages[[19]], CurrentModel], 
          ChartLabels -> MNISTCategoryIndexToLabelMap]}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/MNIST-Example/MNISTDemo2.png)

So, we can see that the official MNIST label was a 3 for this digit, but we can see from our probability distribution that although 3 was not the highest probability label, it was the second highest.

#Reference
[LeCun et al., 1998a]
Y. LeCun, L. Bottou, Y. Bengio, and P. Haffner. "Gradient-based learning applied to document recognition." Proceedings of the IEEE, 86(11):2278-2324, November 1998 http://yann.lecun.com/exdb/publis/pdf/lecun-98.pdf
