#SLAMBench Datasets

SLAMBench/SLAMFuse datasets are compiled using a provided tool that is called ```dataset-generator```. After compiling all the dependencies and SLAMBench itself, you will have access to the dataset generator. This tool is not as clearly documented as the evaluation steps as it is extensively  dependent on the supported datasets by SLAMBench/SLAMFuse. 

# Basic usage:

To create a new dataset, first navigate to the directory where you have compiled SLAMBench/SLAMFuse. You can then call the dataset generator by calling 
```
cd <SLAMBench Directory>/slamfuse
./build/bin/dataset-generator
```
A default message will then appear:
```
   Please define the dataset type using the -d argument.
   Possible values are: iclnuim, tum, eurocmav, icl, svo, bonn, ethi, uzhfpv, OpenLORIS

   To have details of arguments for any type of dataset you are interested by,
   Please run the help mode for this dataset (e.g ./build/bin/dataset-generator -d tum)
```

After calling this dataset-generator, you need to setup the correct parameters to compile a dataset successfully. This is indicated for two example cases, TUM and EuRoC:

```
# Basic example of the command.

./build/bin/dataset-generator -d eurocmav <options to compile the dataset such as with or without a gray variant> -i <location of the raw dataset> -o <location to output the dataset>

# Example for EuRoC
    ./build/bin/dataset-generator -d eurocmav -i <location of the raw dataset> -o <location to output the dataset>
    "set to true or false to specify if the STEREO GREY stream need to be include in the slam file."
    "sset to true or false to specify if the STEREO RGB stream need to be include in the slam file."
    "set to true or false to specify if the GROUNDTRUTH POSE stream need to be include in the slam file." 
    "set to true or false to specify if the IMU stream need to be include in the slam file."
  
# Example for TUM
    ./build/bin/dataset-generator -d tum -i <location of the raw dataset> -o <location to output the dataset>
    "set to true or false to specify if the GREY stream need to be include in the slam file."
    "set to true or false to specify if the RGB stream need to be include in the slam file."
    "set to true or false to specify if the DEPTH stream need to be include in the slam file."
    "set to true or false to specify if the GROUNDTRUTH POSE stream need to be include in the slam file."
    "set to true or false to specify if the ACCELEROMETER stream need to be include in the slam file."
```

Note that sometimes because of an error with the console output of the dataset tool, the tool may not put these outputs and will report failure to compile the dataset. This issue was fixed in my version of SLAMFuse and as such uses a different method to compile the dataset.

```
# Example for EuRoC
    ./build/bin/dataset-generator -d eurocmav 1 1 1 1 1 -i <location of the raw dataset> -o <location to output the dataset>
  
# Example for TUM
    ./build/bin/dataset-generator -d tum 1 1 1 1 1 -i <location of the raw dataset> -o <location to output the dataset>
```
Note: if you are using or generating a dataset, you must make sure you have that respective data in the dataset format. For example if you have IMU for eurocmav, make sure you have that information while creating the dataset in order to avoid an error during dataset compilation. 

Note 2: Make sure you have exactly the same number of images to the amount of rows for your ground truth. Otherwise an error will be reported. 