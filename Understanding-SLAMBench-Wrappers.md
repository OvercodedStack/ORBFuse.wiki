# SLAMBench Algorithms

SLAMBench supports a varierity of SLAM Algorithms as denoted in the original repository. These are:


SLAMBench is a SLAM performance benchmark that combines a framework for quantifying quality-of-result with instrumentation of accuracy, execution time, memory usage and energy consumption. It also include a graphical interface to visualize these information.

SLAMBench offers a platform for a broad spectrum of future research in jointly exploring the design space of algorithmic and implementation-level optimisations. It targets desktop, laptop, mobile and embedded platforms. Some of the benchmarks (in particular KFusion) were tested on Ubuntu, OS X and Android (more information about android here [https://github.com/bbodin/slambench-android](https://github.com/bbodin/slambench-android)).

SLAMBench currently supports the following algorithms:

 * ORB-SLAM3 [Campos et al, ARXIV'20]: C++ as distributed by https://github.com/UZ-SLAMLab
 * ReFusion [Palazollo et al. IROS'19]: CUDA as distributed by https://github.com/PRBonn
 * OpenVINS [Geneva et al. IROS'19]: C++ as distributed by https://github.com/rpng/
 * Supereight [Vespa et al. RA-L'18]: C++, OpenMP as distributed by https://github.com/emanuelev  
 * BundleFusion [Dai et al. ACM TOG'17]: CUDA as distributed by https://github.com/niessner
 * SemanticFusion [McCormac et al. ICRA'17]: CUDA as distributed by https://github.com/seaun163
 * ORB-SLAM2 [Mur-Artal et al, TOR'15 and TOR'17]: C++ as distributed by https://github.com/raulmur
 * DSO [Engel et al. Arxiv'16]: C++ as distributed by https://github.com/JakobEngel
 * ElasticFusion [Whelan et al, IJRR'16]: CUDA as distributed by https://github.com/mp3guy
 * InfiniTAMv2 [Kahler et al, ISMAR'15]: C++, OpenMP and CUDA versions as distributed by https://github.com/victorprad/
 * KinectFusion [Newcombe et al. ISMAR'11]: C++, OpenMP, OpenCL and CUDA inspired by https://github.com/GerhardR
 * LSDSLAM [Engel et al, ECCV'14]: C++, and threaded as distributed by https://github.com/tum-vision/ and modified by https://github.com/mp3guy
 * MonoSLAM [Davison et al, TPAMI'07]: Original version as distributed by https://github.com/hanmekim/
 * OKVIS [Leutenegger et al, IJRR'15]: Original version as distributed by https://github.com/ethz-asl
 * PTAM [Klein et al, ISMAR'07 and ECCV'08]: Original version as distributed by https://github.com/Oxford-PTAM/
 * SVO [Forster et al, ICRA'14]: Original version as distributed by https://github.com/uzh-rpg/rpg_svo/ (a more recent version available at http://rpg.ifi.uzh.ch/svo2.html)

  **IMPORTANT: If you use any of those algorithms in scientific publications, you should refer to the respective publications.**

# Basic SLAMBench operations

SLAMBench SLAM algorithms are essentially the original SLAM algorithms which are modified with a wrapper in order for SLAMBench to control the rate of information that is sent to the SLAM Algorithm. This is further enhanced by SLAMBench by controlling the initialization and destruction of the algorithm. SLAMFuse creates .SLAM files which are essentially binary files that compile a dataset into a universal format that SLAMFuse/SLAMBench uses to test SLAM Algorithms on. Because of this, SLAMFuse actually sends as closely binary image file into the SLAM algorithm. 


Everything below this line is taken from the SLAMBench 3.0 repository.

## How to add a new benchmark in SLAMBench ? ##

The main reason to provide a new version of SLAMBench is not only because of the introduction of new benchmarks but also because we provide now 
a clear and specific API for SLAM algorithms to be implemented in order to add a new algorithm.

```
void sb_new_slam_configuration(SLAMBenchConfiguration ** slam_settings) ;
bool sb_init_slam_system(SLAMBenchConfiguration * slam_settings) ;
bool sb_update_frame (Sensor * type) ;
bool sb_process_once () ;
bool sb_clean_slam_system();
bool sb_update_outputs(SLAMBenchUI * );
```

**If each of those functions are correctly implemented for a specific implementation of a specific algorithm, then this algorithm is compatible with SLAMBench and ben be evaluated as well.**

In this section we will present those functions one by one.


### bool sb_new_slam_configuration(SLAMBenchLibraryHelper * slam_settings)  ###

This function is called first, and only once, SLAM systems is expected to provide its parameters.

Example :

```

 bool sb_new_slam_configuration(SLAMBenchLibraryHelper * slam_settings)  {
     slam_settings->addParameter(TypedParameter<float>("c", "confidence",     "Confidence",      &confidence, &default_confidence));
     slam_settings->addParameter(TypedParameter<float>("d", "depth",          "Depth",           &depth,      &default_depth));
     slam_settings->addParameter(TypedParameter<int>  ("td", "textureDim",      "textureDim",       &textureDim,      &default_textureDim));
     return true;
 }

```

should always return ``true`` or an exception will be raised.

 
### bool sb_init_slam_system(SLAMBenchLibraryHelper * slam_settings)   ###

This function is called second, and only once, SLAM systems is expected to allocate memory, retrieve sensor informations.


To retrieve sensor there is ``SensorFinder`` :
```
	slambench::io::CameraSensorFinder sensor_finder;
	auto rgb_sensor = sensor_finder.FindOne(slam_settings->get_sensors(), {{"camera_type", "rgb"}});
```

SLAM systems are also expected to define there output, there is one mandatory output, the pose:

```
pose_output = new slambench::outputs::Output("Pose", slambench::values::VT_POSE, true);
slam_settings->GetOutputManager().RegisterOutput(pose_output);
should always return ``true`` or an exception will be raised.
```

### bool sb_update_frame (SLAMBenchLibraryHelper *  slam_settings, slambench::io::SLAMFrame* s)  ### 

The frame ```s``` is the next frame to process in the dataset (ordered by timestamps).

When ```sb_update_frame``` return ```false```, then ```sb_update_frame``` will be directly call again with the next frame, if it return ```true````, then ```sb_process_once``` will be called once.

### bool sb_process_once (SLAMBenchLibraryHelper * slam_settings)   ###  
 
should always return ``true`` or an exception will be raised.

### bool sb_clean_slam_system()  ###

This function is called last, and only once, SLAM systems is expected to clean everything (free memory).

```
 bool sb_clean_slam_system() {
     delete eFusion;
     delete inputRGB;
     delete inputDepth;
     return true;
 }

```

should always return ``true`` or an exception will be raised.

### bool sb_update_outputs(SLAMBenchLibraryHelper * slam_settings, const slambench::TimeStamp *timestamp)  ###  

The algorithm will return visible outputs (Pose, Point cloud, Frames) as defined by the ```sb_init_slam_system``` function.

Example :

```

 bool sb_update_outputs(SLAMBenchLibraryHelper *lib, const slambench::TimeStamp *ts_p) {
		slambench::TimeStamp ts = *ts_p;

		if(pose_output->IsActive()) {
			// Get the current pose as an eigen matrix
			Eigen::Matrix4f mat = eFusion->getCurrPose();

			std::lock_guard<FastLock> lock (lib->GetOutputManager().GetLock());
			pose_output->AddPoint(ts, new slambench::values::PoseValue(mat));
		}


```

should always return ``true`` or an exception will be raised.

 
