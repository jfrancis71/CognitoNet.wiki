#Arguments

CNImportImage[image,width]

CNImportImage[image,{width,height}]

CNImportImage["file",width]

CNImportImage["file",{width,height}]

#Description

CNImportImage reads an image in and returns the image in image format, i.e. grayscale with the first row in the matrix representing the bottom of the image. The image referred to in the arguments is a Mathematica Image type. File can reference either a file on the hard disk or an http url.

The main purpose of this function is to provide a compact way to both resize an image and convert it to grayscale (which many neural nets in CognitoNet expect).

#Examples

    CNImportImage["ExampleData/lena.tif", 128]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/References/Functions/CNImportImage/ans1.png)