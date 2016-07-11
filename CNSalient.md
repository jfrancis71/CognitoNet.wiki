    <<CNDream.m
    {Show[updateStep[[1]] // Image, ImageSize -> Small], 
     Show[validationSet[[5, 1]], ImageSize -> Small], 
     Show[CNSalient[1, validationSet[[5, 1]], CNConvertGPUToCPU[model2]] //
     Image, ImageSize -> Small]}

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Reference/Functions/CNSalient/Example1.png)