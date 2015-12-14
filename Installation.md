The Caltoopia SDK and run-time is primarily designed to run on a Linux
system and is at the moment only tested for the setup below. Below is
steps needed to get going if you are starting from scratch (like no
operating system). After these steps you should be able to watch video
in the MPEG decoder app and listen audio in the VoxBox demo.

1.  Start by downloading the latest Ubuntu 12.10.
2.  Download Java from Oracle (the OpenJDK might work, but I prefer
    Oracle to be on the safe side) and run the install script
3.  Download Eclipse Classic 4.2.1, 182 MB

4.  Start Eclipse
5.  Choose “Install new software” from the “Help”-menu
6.  Install “Xtext” (version 2.x)
7.  Install "C/C++ Development Tools
8.  Add update site: “Caltoopia - http://www.caltoopia.org/eclipse”
9.  Then install the Caltoopia SDK plugin from that update site
10. Exit Eclipse and open up a terminal window
11. Install git:

        sudo apt-get install git

12. Install SDL (this only needed for the video demos):

        sudo apt-get install libsdl1.2-dev

13. Install the XML2 library (needed by the runtime system):

        sudo apt-get install libxml2-dev

14. Check out the source code for the Caltoopia runtime system:

        git clone https://github.com/Caltoopia/caltoopia-linux-runtime.git

15. Move to the source code directory and compile it and install it:

        cd caltoopia-linux-runtime

    and

        make && make install

That’s it. Now you are ready to start programming using Caltoopia. For
instructions on how to run the demo application take a look [here].  

  [here]: http://www.caltoopia.org/wordpress/?page_id=99
    "Getting started with the demos!"