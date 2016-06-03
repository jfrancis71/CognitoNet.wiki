Gather video data.

downsample from the raw video data to something more manageable:

    <<CNNeuralCore.m

    filenames = 
       FileNames[
          "C:\\Users\\julian\\ImageDataSets\\NoEntrySigns4\\Raw\\*"];

    Map[Export[
       "C:\\Users\\julian\\ImageDataSets\\NoEntrySigns4\\Downsampled\\" <>
          FileBaseName[#] <> ".avi", CNImportMovie[#, 256]] &, filenames];