#HMFT
CODE for HMFT: Robust Visual Tracking through Hedging Multiple Features

#Description
This repository offers an implementation of an object-tracking algorithm that utilizes the hedging strategy to integrate multiple visual features. Correlation filters are trained for each feature, and their contributions are adaptively weighted to enhance both accuracy and robustness. In addition, an adaptive window is applied to emphasize the target region and minimize boundary effects. 

#Dataset Information
OTB-2015 https://pan.baidu.com/s/1TC6BF9erhDCENGYElfS3sw password: 9x8q
GOT-10k http://got-10k.aitestunion.com/downloads
LaSOT http://vision.cs.stonybrook.edu/~lasot/download.html
UAV123 https://ivul.kaust.edu.sa/benchmark-and-simulator-uav-tracking-dataset
Temple color 128 https://pan.baidu.com/s/1vMBNieEzkEWxNJBLC8-wfg password: bn84
Place downloaded datasets under the "data/" directory.

#Code Information
run_tracker.m--Entry point for running experiments
trackerMain.m--core tracker implementation
run_HMFT.m--the interfance for benchmark testing

#Requirements
Matlab2018
VS2015
Cuda11.1

#Usage
1.Install the vl_feat toolbox in your current path
   http://www.vlfeat.org/
2.Run features/compile.m to comile calcIIF.cpp and im2colstep.c. 
3."assignToBins1.c", "gradientMex.cpp", "imResample.cpp" are from Pitor Dollar's toolbox. 
   If these compiled files do not work with your system, get it from
   http://vision.ucsd.edu/~pdollar/toolbox/doc/index.html
4.Download the VGG-NET-19 mat file and put into the model folder using the link
  http://www.vlfeat.org/matconvnet/models/imagenet-vgg-verydeep-19.mat 
5.Downloading MatConvNet and compile it 
  cd./matconvnet/matlab
  install details http://www.vlfeat.org/matconvnet/install/
6.Run the main entry file run_tracker.m
  "run_HMFT" is the interface for benchmark testing
