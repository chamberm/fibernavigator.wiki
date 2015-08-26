These instructions explain how the Fibernavigator can be built on Ubuntu. They should also be applicable to different Linux distros. 

Dependencies
------------

Make sure to have a compiler installed:

    sudo apt-get install -y g++ build-essential

Install the Gtk and OpenGL related dependencies:

    sudo apt-get install libgtk2.0-dev libglew1.6-dev freeglut3-dev

Install the zlib dependency:

    sudo apt-get install  zlib1g-dev

Install Cmake to generate solutions:

    sudo apt-get install cmake cmake-curses-gui

On Ubuntu 12.04, wxWidgets 3 is not directly available in synaptic. It needs to be compiled by hand:

- Download the source code: https://sourceforge.net/projects/wxwindows/files/3.0.2/wxWidgets-3.0.2.tar.bz2
- Unarchive to the directory of your choice.
- Configure the solution using ``./configure --with-opengl``
- Build wxWidgets with ``make``

Building the Fibernavigator
---------------------------

- Checkout the source code.
- Create a build directory at the same level as the source directory.
- Go to the build directory.
- Do ``ccmake ../src``
- Press ``c`` for configuration.
- You may need to set the path to wx-config in wxWidgets_CONFIG_EXECUTABLE. It will be in the lib subdirectory of the wxWidgets build directory.
- Type ``make`` to build the application.

-------------

OpenGL drivers
--------------

If you use a Nvidia card, we strongly suggest using Nvidia's closed-source drivers to run the Fibernavigator. 

Building the Fibernavigator
---------------------------

- Checkout the source code.
- Create a build directory at the same level as the source directory.
- Go to the build directory.
- Do ``ccmake ../src``
- Press ``c`` for configuration, and press again.
- Toggle config mode options and uncheck "BUILD_LGHTWEIGHT_GUI" to enable all features.
- If there was no error, press ``g`` to generate the build system, including the Makefiles.
- Type ``make`` to build the application.

If the build succeeds, your compiled Fibernavigator should be in the bin subdirectory.