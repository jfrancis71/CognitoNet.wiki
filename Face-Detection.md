
First download and install a pretrained Face recognition model:

Go to <https://sites.google.com/site/julianwfrancis/cognitonet-pretrained-models>
and download the files FaceDetectionNet1 and GenderDetectionNet1

Install them in a subdirectory called FaceNet under your $CNModelDir directory.

Attach a camera to the computer and run:
   
    <<Face\\FaceNet.m
    CNFaceDetection[True, 0]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/Face-Detection/FaceDemo1.png)

    CNFaceWithGenderDetection[True,18]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/Face-Detection/FaceDemo2.png) 

    CNFaceWithGenderDetection[True,18]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/Face-Detection/FaceDemo3.png)


The first argument to CNFaceAndGenderDetection  controls whether it presents the image as the camera sees it, or to reverse it in a way that mimics a mirror. Which is better is a matter of personal preference. The second argument just puts spaces before the main output, this is useful if you are using a built in camera above the screen and want to horizontally align the output with the webcam (to make it more like a mirror). These two functions do not return (abort to exit), but run continuously at approximately frame rate depending on computer speed.

To find faces within an image you can use the following illustrated functions. This searches across positions and different scales. There is a CNFaceLocalization function which is equivalent, but doesn't attempt gender recognition.

    CNFaceWithGenderLocalization[CNImportImage["ExampleData/lena.tif", 128]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/Face-Detection/FaceDemo4.png)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/Face-Detection/FaceDemo5.png)

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Examples/Face-Detection/FaceDemo6.png)


Video Demo:<https://www.youtube.com/watch?v=TdRtUnSppB0>

Each frame for this video was processed using a width of 640. It uses a significant amount of memory (several GB) and takes about 3 minutes on a modern server. The previous images (at lower widths) run happily on an old laptop.

#Reference

The neural network was originally trained using data supplied by:

H.-W. Ng, S. Winkler., Proc. IEEE International Conference on Image Processing (ICIP), Paris, France, Oct. 27-30, 2014.,
 http://vintage.winklerbros.net/Publications/icip2014a.pdf

http://vintage.winklerbros.net/facescrub.html
