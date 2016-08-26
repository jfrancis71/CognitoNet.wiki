    ListPlot3D[Table[CNLogisticFn[Max[
       CNConvertGPUToCPU[
          CNForwardPropogate[
          ImagePad[validationSet[[5247, 1]], {{y, 0}, {0, x}}], 
          model[[1 ;; 12]]]]]]
       , {y, -4, +4, .5}, {x, -4, +4, .5}]]


![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/TranslationInvariance.png)


    Table[CNLogisticFn[
       Max[CNForwardPropogate[
       ImageResize[ImagePad[validationSet[[5247, 1]], a], 64], 
       model[[1 ;; 12]]]]], {a, -6, +6}] // ListPlot

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/ScaleInvariance.png)

    Map[{#, CNLogisticFn[Max[CNForwardPropogate[#, model[[1 ;; 12]]]]]} &,
       Table[ImageRotate[validationSet[[5247, 1]], a], {a, -.4, +.4, .1}]]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/Detector2/RotationInvariance.png)

