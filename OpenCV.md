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

* Configuration Properties
	* Debugging
		* Environment
			* `PATH=$(SolutionDir)packages\opencv3.1.redist.1.0\build\native\bin\$(Platform)\v140\$(Configuration);%PATH%;`
	* Linker
		* General
			* Additional Library Directories
				* `$(SolutionDir)packages\opencv3.1.1.0\build\native\lib\$(Platform)\v140\$(Configuration)`
		* Input
			* Additional Dependencies
				* Add all `*.lib` filenames.(Debug: opencv_world310d.lib, Release: opencv_world310.lib)

```xml
  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|Win32'">
    <LocalDebuggerEnvironment>PATH=$(SolutionDir)packages\opencv3.1.redist.1.0\build\native\bin\$(Platform)\v140\$(Configuration);%PATH%;</LocalDebuggerEnvironment>
  </PropertyGroup>
  <ItemDefinitionGroup Condition="'$(Configuration)|$(Platform)'=='Debug|Win32'">
    <Link>
      <AdditionalLibraryDirectories>$(SolutionDir)packages\opencv3.1.1.0\build\native\lib\$(Platform)\v140\$(Configuration);%(AdditionalLibraryDirectories)</AdditionalLibraryDirectories>
      <AdditionalDependencies>opencv_world310d.lib;%(AdditionalDependencies)</AdditionalDependencies>
    </Link>
  </ItemDefinitionGroup>
```