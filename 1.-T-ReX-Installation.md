# Getting Started With T-ReX
The TRansient Reactor Excursion Simulator (T-ReX) is a code that solves the time-dependent transport equation with the explicit representation of delayed neutrons using the Improved Quasi Static (IQS) method.  It does so in a hybrid manner, where the flux shape is found stochastically with the KENO Monte Carlo code and the point kinetics equations are solved deterministically. The following guide describes how to build T-ReX on linux based systems, provides descriptions of setting up the necessary files for running transient simulations, a brief overview of IQS theory is given, and how the theory is applied in T-ReX.

# Distribution of T-ReX
The T-ReX source code is maintained on a private GIT repository hosted on the University of Florida's HiperGator.  Access is controlled via public SSH keys.  To get access to the repository please save your publish SSH key then do the following
1. Create an issue under the Issues panel of this git repository
2. Write a little note about what you are doing, e.g., uploading public SSH key for my new macbook pro.
3. Upload the key
4. Assign this task to ZanderUF

The following method for generating SSH keys is taken from [here](https://git-scm.com/book/en/v2/Git-on-the-Server-Generating-Your-SSH-Public-Key)

First, you should check to make sure you don’t already have a key. By default, a user’s SSH keys are stored in that user’s ~/.ssh directory. You can easily check to see if you have a key already by going to that directory and listing the contents:

     $ cd ~/.ssh 
     $ ls 
     authorized_keys2  id_dsa       known_hosts 
     config            id_dsa.pub

You’re looking for a pair of files named something like id_rsa and a matching file with a .pub extension. The .pub file is your public key, and the other file is your private key. If you don’t have these files (or you don’t even have a .ssh directory), you can create them by running a program called ssh-keygen, which is provided with the SSH package on Linux/Mac systems and comes with Git for Windows:

    $ ssh-keygen
    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/schacon/.ssh/id_rsa):
    Created directory '/home/schacon/.ssh'.
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in /home/schacon/.ssh/id_rsa.
    Your public key has been saved in /home/schacon/.ssh/id_rsa.pub.
    The key fingerprint is:
    d0:82:24:8e:d7:f1:bb:9b:33:53:96:93:49:da:9b:e3 schacon@mylaptop.local

First it confirms where you want to save the key (.ssh/id_rsa), and then it asks twice for a passphrase, which you can leave empty if you don’t want to type a password when you use the key.

Now, each user that does this has to send their public key to you or whoever is administrating the Git server (assuming you’re using an SSH server setup that requires public keys). All they have to do is copy the contents of the .pub file and email it. The public keys look something like this:

    $ cat ~/.ssh/id_rsa.pub
    ssh-rsa AAAAB3NzaC1yc2EAAAABIwAAAQEAklOUpkDHrfHY17SbrmTIpNLTGK9Tjom/BWDSU
    GPl+nafzlHDTYW7hdI4yZ5ew18JH4JW9jbhUFrviQzM7xlELEVf4h9lFX5QVkbPppSwg0cda3
    Pbv7kOdJ/MTyBlWXFCR+HAo3FXRitBqxiX1nKhXpHAZsMciLq8V6RjsNAQwdsdMFvSlVK/7XA
    t3FaoJoAsncM1Q9x5+3V0Ww68/eIFmb1zuUFljQJKprrX88XypNDvjYNby6vw/Pb0rwert/En
    mZ+AW4OZPnTPI89ZPmVMLuayrD2cE86Z/il8b+gw3r3+1nKatmIkjn2so1d01QraTlMqVSsbx
    NrRFi9wrf+M7Q== schacon@mylaptop.local

Note, for EVERY computer you want to use to clone T-ReX you need to have a unique id\_rsa.pub key.  This includes your account on the HiperGator.

## Cloning T-ReX on the HiperGator 
The following instructions are for cloning T-ReX on the HiperGator.  The important part about cloning on the HiperGator is to make sure you are doing so on a development node.  Development nodes are necessary as the T-ReX repository is quite large.

    $ ssh username@hpg2.rc.ufl.edu
    $ ssh dev5
    $ cd /ufrc/goluoglu/itar/username
    $ module add git
    $ git --version
    $ should say version "1.9.0" or something – this is just to verify git is loaded
    $ git clone goluoglu@git.rc.ufl.edu:TDKENO2.0.git
    ***DO keep the "goluoglu” before the @, DO NOT put your username***
    $ should display info about cloning successful

IF not successful, the repo may be too big and requires more memory to clone.
In that case try the following:

    $ module load ufrc
    $ srundev --mem=48gb --time=01:00:00 --nodes=1  --ntasks=4
    $ git clone goluoglu@git.rc.ufl.edu:TDKENO2.0.git

SUCCESS!?
There should be a directory with the files called _TDKENO2.0_

## Cloning on a personal computer
Make sure you uploaded the correct id_pub.rsa.  Make sure you have git installed on your computer.  Install instructions for git can easily be found, for example [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). If you are not sure if you have git try typing the following in a terminal:

    $ git --version
    should say version "1.9.0” or something – this is just to verify git is loaded
    $ git clone goluoglu@git.rc.ufl.edu:TDKENO2.0.git
    ***DO keep the "goluoglu" before the @, DO NOT put your username***
    $ git clone goluoglu@git.rc.ufl.edu:TDKENO2.0.git

An additional repository is used to keep track of various tools for T-ReX simulations.  This includes the TREAT input generator, a volumes extractor and some other tools.

    $ git clone goluoglu@git.rc.ufl.edu:T-ReX_tools.git

# Building T-ReX 
Building T-ReX so you can run simulations requires the creation of 3 executables, referred to as _trex_, _kenova_, and _kenovi_.  Since we utilize a modified form of the Monte Carlo code KENO (either KENO V.a or KENO-VI) we explicitly build KENO V.a (_kenova_) and KENO-VI (_kenovi_) executable.  Since we have to build KENO we rely on the SCALE 6.2 build system.  Much of the code within SCALE 6.2 is highly dependent one on another and as such it is difficult to pull away only the KENO parts of the code.  The T-ReX source code is not a part of the SCALE 6.2 build system, and is contained under the /packages directory.  At this time T-ReX with SCALE 6.2 KENOs only works consistently on linux based operating systems.  We proceed by highlighting the differences between building on the HiperGator and a typical linux machine.

## Building on the HiperGator
Since the HiperGator has many compilers available to the user without requiring any installation, the build is somewhat simplified and relatively consistent.  The canonical build script for the HiperGator can be found under:
     
    /TDKENO2.0/scale6.2/script/Linux_intel2017_openmpi1.10.2.cmake

This script makes use of INTEL compilers from 2017 and OPENMPI/1.10.2
       Edit _Linux_intel2017_openmpi1.10.2.cmake_ file

Change 

    SRCPATH=/ufrc/goluoglu/itar/zanderm/TDKENO2.0/scale6.2

to point to your scale6.2 source code

Change 

    export INSTALL_PATH=/ufrc/goluoglu/itar/zanderm/sc2 

to a path you have access too, PLEASE do no override mine!!

If you want, change the data directory, though it doesn't matter much. 

     DATA=/ufrc/goluoglu/itar/zanderm/data

I would start a development session with multiple cores for faster building

     $ module load ufrc
     $ srundev --time=120:00 --cpus-per-task=16

Execute the following commands to load the proper variables

     $ module purge
     $ module load cmake/3.6.3 intel/2017.1.132 qt/4.8.3 java/1.8.0_31 doxygen/1.8.3.1
     $ module load openmpi/1.10.2

Run the script pointing to the source code (two directories back typically, that is the '../..' part

     $ ./Linux_intel2017_openmpi1.10.2.cmake ../..

.... lots of output ....
once its done

     $ make -j16 install
Should be good!

Executables are available under whatever you set _INSTALL_PATH_ to.

## Linux Based Machines
T-ReX and SCALE 6.2 have dependencies on several libraries that are required before you can install. They are as follows:

- LAPACK/BLAS: should be available with INTEL compilers if you are using those.  If not, may need to install them from  [here](http://www.netlib.org/lapack/})
- qt4.8.3: Should be able to download from [here](https://download.qt.io/archive/qt/4.8/4.8.3/).  Note, for whatever reason qt is installed under a directory called /Trolltech by default.
- MPI Openmpi 1.10.2: is the most tested and seems to work.  Note, if you are using INTEL you need openmpi built with INTEL, conversely, if you are using GNU, you need openmpi built with GNU.  We will be using INTEL as it is the most tested.
- INTEL:  intel compilers, we have been using the 2017 edition without issue.
- CMAKE:  Any version greater than 2.8.2.

The main difference between building on the HiperGator vs. a personal machine is the need to specify the location of many compilers.
On skynet these are already installed.  For the location on those see the CMAKE script and the following bashrc profile.   Note, to edit your bash rc file you have to type something like:

    vi ~/.bashrc

If working on skynet you should configure your .bashrc file to look similar to the following one.

    #---Zander bashrc for Skynet
    umask 0007
    #----GNU----#
    export PATH=:/opt/rh/devtoolset-4/root/usr/bin:$PATH
    #export PATH=:/opt/rh/devtoolset-3/root/usr/bin:$PATH
    #export PATH=:/opt/rh/devtoolset-2/root/usr/bin:$PATH
    #export PATH=:/opt/bin:$PATH
    #-----INTEL----#
    #source /opt/intel/composer_xe_2013_sp1/bin/compilervars.sh intel64
    source /opt/intel/compilers_and_libraries_2017.1.132/linux/bin/compilervars.sh intel64
    #----OPENMPI----#
    export PATH=/usr/local/bin:$PATH
    #----This line necessary for running T-ReX------#
    export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
    #-----QT-------#
    export PATH=$PATH:/usr/lib64/qt4/bin
    export PATH=$PATH:/usr/local/Trolltech/Qt-4.8.3/bin
    export PATH=$PATH:.

Below is a sample CMAKE build script configured for SKYNET
    #!/bin/bash
    SRCPATH=/home/project/itar/zanderm/TDKENO2.0/scale6.2.1
    export INSTALL_PATH=/home/project/itar/zanderm/sc621
    OPTIONS="${SRCPATH}/script/options_scale_packages.cmake"
    DATA=/home/project/itar/scale6.2_data/data
    #
    # Remove CMakeCache and Files
    #
    if [ -e CMakeCache.txt ] ; then
        rm -rf CMake*
    fi

    # Allow user to set PACKAGE_LIST_PATH in their environment
    #
    export PACKAGE_LIST_PATH=${PACKAGE_LIST_PATH:-${OPTIONS}}
    # issue the following in command line prior to executing this script

    MPI=/usr/local/bin/
    export PATH=${MPI}:${PATH}
    LAPACK=/opt/intel/compilers_and_libraries_2017.1.132/linux/mkl/lib/intel64
    QT=/usr/local/Trolltech/Qt-4.8.3
    export PATH=${QT}/bin:${PATH}

    cmake \
       -D SCALE_CONFIGURE_OPTIONS_FILE:FILEPATH=${PACKAGE_LIST_PATH} \
       -D SCALE_DATA_DIR:STRING="${DATA}" \
       -D MPI_BASE_DIR:FILEPATH="${MPI}" \
       -D DART_TESTING_TIMEOUT:STRING=3500 \
       -D SCALE_ENABLE_TESTS:BOOL=ON \
       -D SCALE_ENABLE_Ampx:BOOL=ON \
       -D SCALE_ENABLE_AmpxTools:BOOL=ON \
       -D SCALE_ENABLE_REGRESSION_TESTS:BOOL=ON \
       -D SCALE_ENABLE_SAMPLE_TESTS:BOOL=ON \
       -D CMAKE_BUILD_TYPE:STRING=DEBUG \
       -D CMAKE_INSTALL_PREFIX:STRING=${INSTALL_PATH} \
       -D TPL_ENABLE_MPI:BOOL=ON \
       -D SCALE_ENABLE_SequenceOrigami:BOOL=OFF \
       -D CMAKE_C_LINK_FLAGS:STRING="${CMAKE_C_LINK_FLAGS} 
       -L/opt/rh/devtoolset-4/root/usr/lib/gcc/x86_64-redhat-linux/5.3.1 -lstdc++" \
       -D CMAKE_CXX_LINK_FLAGS:STRING="${CMAKE_CXX_LINK_FLAGS} 
       -L/opt/rh/devtoolset-4/root/usr/lib/gcc/x86_64-redhat-linux/5.3.1 -lstdc++" \
       -D CMAKE_Fortran_LINK_FLAGS:STRING="${CMAKE_Fortran_LINK_FLAGS} 
       -L/opt/rh/devtoolset-4/root/usr/lib/gcc/x86_64-redhat-linux/5.3.1 -lstdc++" \
       -D TPL_LAPACK_LIBRARIES:FILEPATH="${LAPACK}/libmkl_lapack95_ilp64.a" \
       -D TPL_BLAS_LIBRARIES:FILEPATH="-L${LAPACK} 
       -lmkl_intel_lp64  -lmkl_lapack95_lp64 -lmkl_core -lmkl_sequential" \
       -D CMAKE_Fortran_FLAGS_DEBUG_OVERRIDE:STRING="-g -O0 -traceback" \
       -D CMAKE_CXX_FLAGS_DEBUG_OVERRIDE:STRING="-g -O0" \
    ${SRCPATH}

Once you have script the above CMAKE script configured properly and the dependencies downloaded you can begin building and installing.

    $ cd TDKENO2.0
    $ cd scale6.2
    $ cd build
    $ mkdir Build_directory_name (e.g. Intel_2017_openmpi1.10.2-HPG2, something that makes sense to you)
    $ cd Build_directory_name
    $ cp ../script/Linux_intel2017_openmpi1.10.2.cmake .

    $ ./Linux_intel2017_openmpi1.10.2.cmake ../..
    .... lots of output ....
    once its done
    $ make -j16 install
Should be good!

Executables are available under whatever you set _INSTALL_PATH_ to