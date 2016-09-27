While PCA is not really an autoencoder method as such, it is still useful as a benchmark to compare autoencoders against.

    images = Import[
       "C:\\Users\\julian\\ImageDataSets\\Distractors\\Distractors.wdx"];

    patches = Flatten[Map[ImagePartition[#, {16, 16}] &, images], 2];

    vecs = RandomSample[
       Map[Flatten[ImageData[#]] &, patches]]; vecs // Dimensions

{523408, 256}

    Table[Show[Partition[vecs[[l]], 16] // Image, ImageSize -> Small], {l,
       1, 16}]


![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/Autoencoders/PCA/TrainingPatches.png)

    {v, d, u} = SingularValueDecomposition[vecs[[1 ;; 10000]]];

Let's look at the reconstruction of example 4 from the patches above:

    Partition[u[[All, 1 ;; 16]].(Transpose[d].Transpose[v])[[1 ;; 16, 4]],
       16] // Image

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/Autoencoders/PCA/ExampleReconstruction.png)


    recons = Transpose[
       u[[All, 1 ;; 16]].(Transpose[d].Transpose[v])[[1 ;; 16]]];

    diff = recons - vecs[[1 ;; 10000]];

    Sqrt[Total[diff^2, 3]/(256*10000)]

0.0814755

Compare with the standard deviation of the image patches:

    StandardDeviation[Flatten[vecs[[1 ;; 10000]]]]

0.301746

We've explained around 73% of the standard deviation

What filters have been learnt by PCA?

    Table[Partition[5*u[[All, f]], 16] // CNHeatMap, {f, 1, 16}]

![output](https://github.com/jfrancis71/CognitoNet/blob/master/doc/images/Training/Autoencoders/PCA/Filters.png)
