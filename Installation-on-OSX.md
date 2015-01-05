## **Tools and Dependencies**
### **CMake**

Download and install [CMake](http://www.cmake.org/cmake/resources/software.html). The recommended version is currently 2.8.


### **Qt 4.8** 

Download [Qt4.8](http://download.qt.io/archive/qt/4.8/4.8.6/qt-opensource-mac-4.8.6-1.dmg) OSX binairies and [debug](http://download.qt.io/archive/qt/4.8/4.8.6/qt-opensource-mac-4.8.6-1-debug-libs.dmg) librairies.


### **FFTW** 
FFTW can be installed by using [Macports](https://www.macports.org/). Once Macports is installed, you can install the needed version of FFTW (version 3.3.4) by calling:

    sudo port install fftw @3.3.4



## **Building on OSX**

1. Go to your fibercompression directory

    `cd fibercompression`


2. Create a new build directory : 

    `mkdir build`


3. Go to your new build directory :

    `cd build`


4. Configure with CMake :

    `ccmake ..`

    Press 'c' to configure

    Press 'c' again for further configuration

    Press 'g' to generate the build system including the Makefiles


5. Create executable :

    `make`


6. Two executables are created : fibercompression (commandline) and fibercompression_gui (interface)


