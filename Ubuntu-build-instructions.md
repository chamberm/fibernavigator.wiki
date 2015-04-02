These instructions explain how the Fibernavigator can be built on Ubuntu. They should also be applicable to different Linux distros. **Those instructions must be used with the rtfmri-coloring-feature branch, which is now build on wxWidgets 3.0.** If you want to build the master version, based on wxWidgets 2.8, see the instructions at the end of the page.

Dependencies
------------

Make sure to have a compiler installed:

::

  sudo apt-get install -y g++ build-essential

Install the Gtk and OpenGL related dependencies:

::

  sudo apt-get install libgtk2.0-dev libglew1.6-dev freeglut3-dev

Install the zlib dependency:

::

  sudo apt-get install  zlib1g-dev

Install Cmake to generate solutions:

::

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

Old wxWidgets 2.8 instructions
------------------------------

Dependencies
------------

Install the wxWidgets dependencies:

::
  
  sudo apt-get install libwxbase2.8-dev libwxbase2.8-0 wx2.8-headers libwxgtk2.8-0 libwxgtk2.8-dev

Install the GLEW dependencies

::
  
  sudo apt-get install libglew1.5 libglew1.5-dev


Install the zlib dependencies:

::
  
  sudo apt-get install  zlib1g-dev


Install Cmake to generate the Makefile for your system:

::
  
  sudo apt-get install cmake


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
- If there was no error, press ``g`` to generate the build system, including the Makefiles.
- Type ``make`` to build the application.

If the build succeeds, your compiled Fibernavigator should be in the bin subdirectory.