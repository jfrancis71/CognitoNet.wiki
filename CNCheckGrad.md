#Arguments

CNCheckGrad[ weight, network, testSet, lossF, epsilon :1/1000000 ]

#Description

Used to verify that the gradients in the network are being calculated correctly.
Note that CNGrad and CNCheckGrad have slightly different parameter format specification. CNCheckGrad takes a neural network which includes heads, so you have to navigate through these. Whereas CNGrad returns just a numeric structure (so that it can be added to for gradient descent).

Note the CNCheckGrad will work differently (due to tie braking) where inputs are numerically identical, so the binarized MNIST is not a good example. This issue can also affect neural nets with padding. It shouldn't affect real world inputs where values are unlikely to be numerically identical. Related to issues of differentiability of max function.

#Example

    faceNet = CNReadModel["FaceNet\\FaceDetectionNet2"];
    pic = CNImportImage["ExampleData/lena.tif", {32, 32}]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNCheckGrad/Out1.png)

    CNDescription[faceNet, pic]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNCheckGrad/Out2.png)

    CNCheckGrad[{1, 1, 17, 2, 2, 5}, faceNet, {pic -> 1}, CNCrossEntropyLoss]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNCheckGrad/Out3.png)

    gw = CNGrad[faceNet, CNToActivations[{pic}], {1}, CNCrossEntropyLoss];
    gw[[1, 17, 2, 2, 5]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNCheckGrad/Out4.png)

Note the extra 1 in navigating CNCheckGrad[{1,1,17,.....] versus gw\[\[1,17,....]] because of the Convolve2DToFilterBank head in the 1st layer of the faceNet network.

Let's check the bias

    CNCheckGrad[{1, 1, 17, 1}, faceNet, {pic -> 1}, CNCrossEntropyLoss]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNCheckGrad/Out5.png)

    gw[[1, 17, 1]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNCheckGrad/Out6.png)
