# OpenCV

[OpenCV](https://opencv.org/)

[opencv/opencv](https://github.com/opencv/opencv),
[opencv/opencv_contrib](https://github.com/opencv/opencv_contrib)

## Characteristic

* Color format is `BGR`.

## Environment

### Official

[Releases](https://opencv.org/releases/)

||Visual Studio|
|----|----|
|vc14|2015|
|vc15|2017|

`x86` may not exist...

### NuGet

* [opencv.win.native](https://www.nuget.org/packages/opencv.win.native/), [opencv.win.native.redist](https://www.nuget.org/packages/opencv.win.native.redist/)
	* 3.1.0
	* 3.2.0 (pre-release)
* [opencv3.1](https://www.nuget.org/packages/opencv3.1/), [opencv3.1.redist](https://www.nuget.org/packages/opencv3.1.redist/)
	* 3.1.0
	* error at `cv::VideoCapture`
* [opencv3](https://www.nuget.org/packages/opencv3/), [opencv3.redist](https://www.nuget.org/packages/opencv3.redist/)
	* 3.0.0

### Local build

* Set [opencv/opencv_contrib](https://github.com/opencv/opencv_contrib) **modules** directory path to `OPENCV_EXTRA_MODULES_PATH`
* Check `BUILD_opencv_world`

### Setup

* Configuration Properties
	* Debugging
		* Environment
			* `PATH=$(SolutionDir)packages\opencv3.1.redist.1.0\build\native\bin\$(Platform)\v140\$(Configuration);%PATH%;`
	* C/C++
		* General
			* Additional Include Directories
				* `$(SolutionDir)packages\opencv\build\include` (not need if get from Nuget.)
	* Linker
		* General
			* Additional Library Directories
				* `$(SolutionDir)packages\opencv3.1.1.0\build\native\lib\$(Platform)\v140\$(Configuration)`
		* Input
			* Additional Dependencies
				* Add all `*.lib` filenames.(Debug: opencv_world310d.lib, Release: opencv_world310.lib)


write to `.vcxproj` file.
```xml
  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|Win32'">
    <LocalDebuggerEnvironment>PATH=$(SolutionDir)packages\opencv3.1.redist.1.0\build\native\bin\$(Platform)\v140\$(Configuration);%PATH%;</LocalDebuggerEnvironment>
  </PropertyGroup>
```

## Types

### cv::Mat

### cv::Mat_<_Tp>

### cv::Matx<_Tp, m, n>

### cv::MatExpr

### cv::Point_<_Tp>

### cv::Point3_<_Tp>

### cv::Size_<_Tp>

### cv::Rect_<_Tp>

### cv::Vec<_Tp, cn>

### cv::Scalar_<_Tp>

### cv::Complex<_Tp>