## Introduction to the G2D model
Grid based 2-Dimensional land surface flood model (G2D) is a squared grid-based 2D surface flood model developed by the Korea Institute of Civil Engineering and Building Technology (KICT). The development history of the G2D model is as follows.

* The G2D model was first developed in 2017.
* In 2018, simulation speed and stability were improved.
* In 2019, GUI was developed as QGIS plug-in. 
* In 2020, the G2D model written by C++ was developed.  
* In 2021, the simulator using NVIDIA GPU was developed.  

The G2D model is being continuously developed by the KICT.  

## G2D GUI
* Tthe G2D GUI for QGIS plug-in (QGIS-G2D).   
  (https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_G2D)

## Download
### Latest version
* The G2D model    
  Including the G2D2019 model executable files, sample data, manual, and source code.   
  https://github.com/floodmodel/G2D/tree/master/DownloadStableVersion  
* CUDA Tool kit  
  The G2D v.2021 and later need to install CUDA tool kit 11.2 or later  
  Even if NVIDIA Graphic card is not used(ex. AMD graphic card etc) and UsingGPU option in the G2D model project file(.g2p) is set 'flase', cudart64_110.dll file is required.    
  cudart64_110.dll file has to be in the folder included in Windows path or in the same folder of G2D.exe.  
 
### QGIS-G2D
- QGIS plugin GUI of G2D model  
  https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_G2D  
