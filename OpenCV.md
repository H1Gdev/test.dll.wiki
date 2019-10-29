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

## Tips

### cv::Mat

```cpp
// 3 x 3
// bit depth unsigned char, channels 3
cv::Mat matrix(3, 3, CV_8UC3);
```

`CV_<bit depth>C<channels>`

* \<bit depth> [ 8 | 16 | 32 | 64 ][ U | S | F ]
* \<channels> [ 1 | 2 | 3 | 4 ] | (?)

```cpp
// Zero matrix
cv::Mat zeros = cv::Mat::zeros(3, 3, CV_8UC3);
// Identity matrix
cv::Mat eye = cv::Mat::eye(3, 3, CV_8UC3);
// All ones matrix
cv::Mat ones = cv::Mat::ones(3, 3, CV_8UC3);

// Inverse matrix
cv::Mat inv = matrix.inv();
```