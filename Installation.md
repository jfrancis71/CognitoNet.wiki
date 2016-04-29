###1. Pull the repository from github.

###2. You need to setup Mathematica so it knows where to find the CognitoNet files:

    - Mathematica needs to know where to find the CognitoNet code.
    - CognitoNet needs to know where to find the training models.
    - CognitoNet needs to know where to find the datasets.

   On my system I altered file: "C:\\Users\\Julian\\AppData\\Roaming\\Mathematica\\Kernel\\init.m"
   and added the following lines:

            (* CognitoNet additions *)
            $Path=AppendTo[$Path,"C:\\users\\julian\\My Documents\\github\\CognitoNet\\lib"];
            $Path=AppendTo[$Path,"C:\\users\\julian\\My Documents\\github\\CognitoNet\\apps"];
            $CNModelDir="C:\\Users\\Julian\\Google Drive\\Personal\\Computer Science\\WebMonitor\\";
            $CNDataDir="C:\\Users\\Julian\\ImageDataSets\\";


      The first two lines appends to the search path so Mathematica knows where to find the packages. You should alter these to
      the locations where you pulled the repository. If this is installed successfully you should see your folder in the
      $Path variable when you next restart Mathematica.

      $CNModelDir is where trained models are stored. It can be any folder on your system that you have read/write access to. You will need to set this variable to read in pretrained models. This variable is also used by the checkpoint functions which are useful for long training sessions. An advantage of using Google Drive is that the latest checkpoint'd neural network is available potentially on other systems. Also a simple JPG image can be stored under this folder indicating the general progress of the training session. This can be viewed by a smartphone away from the training system.

      $CNDataDir is where training/validation/test data is stored. Again this can be anywhere you have read/write access to. You might choose to use a local drive for this (as opposed to Google Drive) especially if the datasets are very large to avoid depleting your Google storage allocation.

###3. Install examples:

3.1 Install MNIST

3.1.1.  Download and install the MNIST data set.
    It is currently available from http://yann.lecun.com/exdb/mnist/
    There are 4 files ending in -ubyte. Each of these should be downloaded and uncompressed into the $CNDataDir/MNIST directory.

3.1.2. Download and install a pretrained MNIST model.
   Go to <https://sites.google.com/site/julianwfrancis/cognitonet-pretrained-models>
   and download the file LeNet1.
   Install it in a subdirectory called MNIST under your $CNModelDir directory.

3.2 Install CIFAR-10


3.2.1.  Download and install the CIFAR-10 data set.
    It is currently available from https://www.cs.toronto.edu/~kriz/cifar.html
    you need the CIFAR-10 binary C version.
    There are 6 files ending in .bin. Each of these should be downloaded and uncompressed into the $CNDataDir/CIFAR10directory.

3.2.2 Download and install a pretrained CIFAR-10 model.
   Go to <https://sites.google.com/site/julianwfrancis/cognitonet-pretrained-models>
   and download the file CIFAR10Net1.
   Install it in a subdirectory called CIFAR10 under your $CNModelDir directory.


3.3 Install Face detection models:

download and install a pretrained Face recognition model:

Go to <https://sites.google.com/site/julianwfrancis/cognitonet-pretrained-models>
and download the files FaceDetectionNet1 and GenderDetectionNet1

Install them in a subdirectory called FaceNet under your $CNModelDir directory.



###4. Verify installation:

      Restart Mathematica.

      Type following line into a Mathematica notebook. Mathematica should find the file.
         
         <<CNUtils.m
