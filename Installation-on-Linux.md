**Tools and Dependencies**
***
* **CMake** \\
You can download the binaries of [CMake](http://www.cmake.org/cmake/resources/software.html)
* **Qt 4.8** 
You can download the binairies for your platform at : http://qt-project.org/downloads.  Make sure to get the 4.8 version! If you want to compile in x64 you need to build it yourself by following instructions.
* **FFTW** 
You can download the source at : http://www.fftw.org/download.html and compiled it this way : http://www.fftw.org/fftw3_doc/Installation-on-Unix.html#Installation-on-Unix


**Building on Linux**
***
1. Go to your fibercompression directory
`cd fibercompression`
2. Create a new build directory : 
`mkdir build`
3. Go to your new build directory :
`cd build`
3. Configure with CMake :
`ccmake ..`
Press 'c' to configure
Press 'c' again for further configuration
Press 'g' to generate the build system including the Makefiles
4. Create executable :
`make`
5. Two executables are created : fibercompression (commandline) and fibercompression_gui (interface)


