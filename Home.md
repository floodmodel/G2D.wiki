## Introduction to the G2D model
G2D(Grid based 2-Dimensional land surface flood model)는 한국건설기술연구원에서 개발된 격자 기반의 2차원 지표면 침수해석 모형이다. G2D 모형의 개발 연혁은 다음과 같다.

* G2D 모형은 2017년에 처음 개발되었다.
* 2018년에는 모의 속도와 안정성이 향상되었다.
* 2019년에는 QGIS plug-in으로 GUI가 개발되었다.
* 2020년에는 C++로 작성된 G2D 모형이 개발되었다.
* 2021년에는 NVIDIA GPU를 이용한 가속기법이 개발되었다.

G2D 모형은 한국건설기술연구원에서 지속적으로 개발되고 있다.

## G2D GUI
* QGIS plug-in GUI인 QGIS-G2D를 이용할 수 있다.  
  (https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_G2D)

## Download
### Latest version
* G2D model  
  G2D2020 모형 실행 파일, sample data, manual, source code  
  https://github.com/floodmodel/G2D/tree/master/DownloadStableVersion 에서 다운로드

### CUDA Tool kit  
 * G2D v.2021 이상에서는 CUDA tool kit 11.2 이상의 버전 설치 (Windows 11에서는 12.2 이상).
 * CUDA 11은 Compute Capability 3.5이상을 요구합니다.(GeForce GTX 550 Ti의 경우 2.1 , GeForce RTX 3090의 경우 8.6).
 * NVIDIA Graphic card가 아닌 경우(AMD 등)에도 cudart64_110.dll 파일이 Windows path로 설정된 위치에 있거나  
  cudart64_110.dll 파일을 g2d.exe와 같은 폴더에 배치해야 run이 가능합니다.  
   project file(.g2p)에서 UsingGPU 옵션이 false로 설정된 경우에도 파일이 필요합니다.   

### ETC
 * Windows path로 설정된 위치에 VCOMP140.DLL가 존재해야 합니다.

### QGIS-G2D
- G2D 모형의 QGIS plugin GUI  
  https://github.com/floodmodel/Plugin_repository_QGIS3.10/tree/main/QGIS_G2D 에서 다운로드  

## YouTube video clips
- Data processing tools : [**[Link]**](https://www.youtube.com/watch?v=iC3Qa9iwcus&t=62s)  
- The G2D model : [**[Link]**](https://www.youtube.com/watch?v=lnXc0Z8PRyY)  
- Introduction to the GRM and G2D model (ETRI Open Source Tech Day 2021) : [**[Link]**](https://www.youtube.com/watch?v=OFRqzLPlD2Q)   
