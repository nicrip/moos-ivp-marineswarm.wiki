#Dependencies

This repository requires quite a few dependencies that must be install prior to building.

###The MOOS-IvP applications and libraries

Firstly, since this is a MOOS-IvP project, you must have MOOS-IvP and its associated dependencies installed. Follow the instructions at:

<http://oceanai.mit.edu/ivpman/pmwiki/pmwiki.php?n=Lab.MachineSetup#sec_course_software>

###The BOOST libraries

You can either get the BOOST libraries via aptitude:

    sudo apt-get install libboost-all-dev

Or you can build from source - follow the instructions at:

<http://www.boost.org/doc/libs/1_59_0/more/getting_started/unix-variants.html>

###The Goby libraries (with DCCL)

If you are running Unix with access to aptitude repository adding and downloading, you can install these dependencies as follows - first add the Goby and DCCL repositories:  

    sudo add-apt-repository ppa:dccl-dev/ppa
    sudo add-apt-repository ppa:goby-dev/ppa
    sudo apt-get update

Then install the common and base libraries, as well as the optional MOOS applications (especially pAcommsHandler via:

    sudo apt-get install libgoby2-dev libgoby2
    sudo apt-get install goby2-moos

If you are running on an embedded or ARM processor (like on the PABLO boxes), you will have to install from source. This can be done as follows - first download the Goby source and untar:

    wget "https://launchpad.net/goby/2.1/2.1.1/+download/goby2-2.1.1.tar.gz"  
    tar -xvzf goby2-2.1.1.tar.gz  

Then checkout the DCCL library and install:

    bzr co lp:dccl/3.0 dccl3  
    sudo apt-get install cmake libboost-dev libprotobuf-dev libprotoc-dev protobuf-compiler
    cd dccl3
    ./build.sh

Goby has a number of dependencies, which can be installed via aptitude:

    sudo apt-get install libproj-dev gdal-bin libgmp3-dev libzmq-dev

Then build Goby via:  

    cd goby
    sudo ./DEPENDENCIES debian OR sudo ./DEPENDENCIES ubuntu 
    cd build
    sudo cmake .. -DMOOS_DIR=/home/student/moos-ivp/MOOS/MOOSCore -Dbuild_common=ON -Dbuild_util=ON -Dbuild_acomms=ON -Dbuild_moos=ON -Dbuild_pb=ON -Denable_zeromq=ON -Dbuild_pAcommsHandler=ON
    sudo make install

and making sure to point the MOOS_DIR attribute to the correct MOOSCore library on your machine. There may be a failure correcly building with the boost time library on an ARM processor - this can be fixed by editing the boost header at '/usr/include/boost/thread/xtime.hpp', and replacing all instances of TIME_UTC with TIME_UTC_ (there should only be two instances).
    
###The Armadillo linear algebra libraries

Some behaviours require the Armadillo linear algebra libraries (BHV_RigidNeighbourRegistration and BHV_AssignmentRegistration). You can install Armadillo from source using the following instructions - first install its dependencies:

    sudo apt-get install libarpack++2-dev liblapack-dev libblas-dev libopenblas-base

You may also want to install OpenBLAS, which is a highly optimized BLAS (basic linear algebra subroutines) library (although regular BLAS is used by default during the build of this repository). This can be done using:

    wget "http://github.com/xianyi/OpenBLAS/archive/v0.2.14.tar.gz"
    tar -xvzf v0.2.14.tar.gz
    cd OpenBLAS-0.2.14
    make

however, OpenBLAS is not optimized for ARM, and has issues on these processors (and thus the PABLO boxes). Finally, we can install Armadillo using:

    wget "http://sourceforge.net/projects/arma/files/armadillo-6.100.0.tar.gz"
    tar -xvzf armadillo-6.100.0.tar.gz
    cd armadillo-6.100.0.tar.gz
    cmake .
    sudo make install

###The NLOpt non-linear optimization libraries

Some behaviours require the NLOpt non-linear optimization libraries (BHV_AttractionRepulsionOpt). The NLOpt libraries can be installed via:

    wget "http://ab-initio.mit.edu/nlopt/nlopt-2.4.2.tar.gz"
    tar -xvzf nlopt-2.4.2.tar.gz
    cd nlopt-2.4.2.tar.gz
    ./configure --enable-shared
    make
    sudo make install

###The Octave libraries

The iMSEASOceanModelDirect MOOSApp, which is used to read MSEAS (<http://mseas.mit.edu/>) netCDF files which contain highly realistic interpolated ocean environments (meridional/zonal currents, temperature, salinity, etc.), and to simulate ocean currents via the publishing of DRIFT_X and DRIFT_Y parameters to the simulated vehicles, requires the Octave libraries. These libraries can be installed using:

    sudo apt-get install octave octave-common octave-general octave-octcdf liboctave-dev

Note that the CMakeLists.txt file in the src folder has iMSEASOceanModelDirect commented out by default - uncomment this line if you would like to install the MOOSApp for ocean current simulation. If you do install this MOOSApp, then by default it searches in a mseas_data directory within the base directory of the repo for a specified netCDF (extension .nc) file called 'MIT_redsea_uvw_geo_201412010000_201412011200.nc'.

#Building and using the moos-ivp-marineswarm repository

To build this repository, first check it out using:

    git clone https://github.com/nicrip/moos-ivp-marineswarm.git

Then build using:

    cd moos-ivp-marineswarm
    ./build.sh

Finally, add the bin directory to your PATH environment variable.