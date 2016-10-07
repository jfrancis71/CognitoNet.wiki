GPU training:

This code was evaluated on DogNet:

    gwCPU = CNGrad[model, CNToActivations[trainingSet[[1 ;; 100, 1]]], 
       trainingSet[[1 ;; 100, 2]], CNCrossEntropyLoss]; // AbsoluteTiming

{19.626, Null}

    gwGPU = CNGrad[ CNConvertCPUToGPU[model], 
       CNToActivations[trainingSet[[1 ;; 100, 1]]], 
       trainingSet[[1 ;; 100, 2]], CNCrossEntropyLoss]; // AbsoluteTiming

{7.03279, Null}

    diff = Abs[gwCPU - gwGPU];

    Position[diff, x_ /; x > .0001]

{{1, 11, 1}, {1, 14, 1}, {1, 14, 2, 1, 1}, {1, 14, 2, 1, 2}, {1, 14, 
  2, 1, 3}, {1, 14, 2, 1, 4}, {1, 14, 2, 1, 5}, {1, 14, 2, 2, 2}, {1, 
  14, 2, 2, 3}, {1, 14, 2, 2, 4}, {1, 14, 2, 2, 5}, {1, 14, 2, 3, 
  3}, {1, 14, 2, 3, 4}, {1, 14, 2, 3, 5}, {1, 14, 2, 4, 3}, {1, 14, 2,
   4, 4}, {1, 14, 2, 4, 5}, {1, 14, 2, 5, 5}}


Performance improvements for face localization:

CNObjectLocalization[image, model, .997] // AbsoluteTiming

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Layers/GPULayers/CPUFaceLocalization.png)

CNObjectLocalization[image, 
  CNConvertCPUToGPU[model], .997] // AbsoluteTiming

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Layers/GPULayers/GPUFaceLocalization.png)