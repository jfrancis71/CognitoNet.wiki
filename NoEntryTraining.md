Gather video data.

downsample from the raw video data to something more manageable:

    <<CNNeuralCore.m

    filenames = 
       FileNames[
          "C:\\Users\\julian\\ImageDataSets\\NoEntrySigns4\\Raw\\*"];

    Map[Export[
       "C:\\Users\\julian\\ImageDataSets\\NoEntrySigns4\\Downsampled\\" <>
          FileBaseName[#] <> ".avi", CNImportMovie[#, 256]] &, filenames];


Goals are to localize no entry sign in video at resolution with width 640. We are looking for false negatives better than 90% and false positives of less than 1 frame in 10, ie 1 in 10,000.

