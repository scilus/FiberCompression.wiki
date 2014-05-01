## **Tools and Dependencies**
### **CMake**

Download and install [CMake](http://www.cmake.org/cmake/resources/software.html).


### **Qt 4.8** 

Download [Qt4.8](http://download.qt-project.org/official_releases/qt/4.8/4.8.6/qt-opensource-mac-4.8.6.dmg) OSX binairies and [debug](http://download.qt-project.org/official_releases/qt/4.8/4.8.6/qt-opensource-mac-4.8.6-debug-libs.dmg) librairies.


### **FFTW** 
Download [FFTW3.3.4](http://www.fftw.org/download.html) source and compiled it this way : [Installation on Linux](http://www.fftw.org/fftw3_doc/Installation-on-Unix.html#Installation-on-Unix)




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


