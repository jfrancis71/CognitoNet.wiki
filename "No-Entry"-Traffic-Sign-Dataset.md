The procedure of attempting to gather a large scale dataset of tens of thousands of carefully localized traffic signs was considered too painful to contemplate. So the alternative was to use short sequences of video to generate the requisite level of data.

The typical process was to try and get 3 short video sequences (of about 1 second or so) from each "No Entry" traffic sign taken from different angles. The frames (within a video sequence) are not independent so this dataset is inferior to a dataset using completely independent images, however, it was the most practical solution.

Gathering sufficient data is of course a major challenge, however it is worth noting that it is the positive examples which are expensive to obtain. We have an abundance of negative examples cheaply available. Just point the camera in any direction (without a no entry sign) and film, and unlimited negative examples can be obtained.

To provide localization so that we can extract the patches just around the sign, I utilized some very advanced technology, consisting of a piece of cardboard with a hole in it, and a rubber band:

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/No%20Entry/camera.JPG)

The video should be aligned so that the traffic sign aligns and fills the hole in the cardboard. More specifically, the height should fill the hole. That implies at an angle the width of the sign may be smaller.

The videos are then downsampled to an image of width 256 for easier processing. Each video is then placed into one of four folders:

   Training\Positives (259)
   Training\Negatives (32)
   Validation\Positives (39)
   Validation\Negatives (24)

The numbers in brackets indicates the number of movie shots in that section, i.e. there were 259 movie shots for Training Positives.

    <<CNNeuralCore.m

    filenames = 
       FileNames[
          "C:\\Users\\julian\\ImageDataSets\\NoEntrySigns5v2\\Raw\\*"];

    Map[Export[
       "C:\\Users\\julian\\ImageDataSets\\NoEntrySigns5v2\\Downsampled\\" <>
          FileBaseName[#] <> ".avi", CNImportMovie[#, 256]] &, filenames];



A 64x64 patch is then extracted from each of these videos and organised into a separate training and validation dataset. The training dataset consists of all the patches from Training\Positives along with an equal number from the Training\Negatives folder, so the dataset is balanced, ie has an equal number of positive and negative examples. This dataset is then randomly shuffled. The validation set is processed in the same way. Both datasets are stored in the data folder as .mx files to enable fast and repeatable retrieval.

    trainingPositives[[1 ;; 3, 1 ;; 5]]
![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/NoEntry/examplesTrainingPositives.png)

Note the above is the output from pulling the video sequences off the disk, it retains the video/frame structure. After being grouping into the training data set, the video structure is lost, it is just a randomly shuffled set of labelled positive and negative examples.

The training set contains 33,134 examples in total divided equally into positive and negative examples. The validation set contains 5,942 examples in total.

Note that after training a basic neural net it is sensible to run it over the training and validation set, particularly the positive examples looking for any errors in the training set. There are likely to be some so it is worth doing, and these videos should be deleted and the training and validation sets should be rebuilt.