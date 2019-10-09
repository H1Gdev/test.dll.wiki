# OpenCV

[OpenCV](https://opencv.org/)

## Official

[Releases](https://opencv.org/releases/)

||Visual Studio|
|----|----|
|vc14|2015|
|vc15|2017|

`x86` may not exist...

## NuGet
* [opencv.win.native](https://www.nuget.org/packages/opencv.win.native/), [opencv.win.native.redist](https://www.nuget.org/packages/opencv.win.native.redist/)
	* 3.1.0
	* 3.2.0 (pre-release)
* [opencv3.1](https://www.nuget.org/packages/opencv3.1/), [opencv3.1.redist](https://www.nuget.org/packages/opencv3.1.redist/)
	* 3.1.0
	* error at `cv::VideoCapture`
* [opencv3](https://www.nuget.org/packages/opencv3/), [opencv3.redist](https://www.nuget.org/packages/opencv3.redist/)
	* 3.0.0

### Setup

use **Release**.

* Configuration Properties
	* Debugging
		* Environment
			* `PATH=$(SolutionDir)packages\opencv3.redist.3.0.0.1\build\native\bin\$(Platform)\v120\Release;%PATH%;`
	* Linker
		* General
			* Additional Library Directories
				* `$(SolutionDir)packages\opencv3.3.0.0.1\build\native\lib\$(Platform)\v120\Release`
		* Input
			* Additional Dependencies
				* Add `*.lib` filenames.(ippicvmt.lib, opencv_bgsegm300d.lib, etc.)
