```
###    Install Scipion (UBUNTU 18.04)

#    Download Scipion and Scipion-PKPD
cd ~/git/
git clone https://github.com/I2PC/scipion.git
git clone https://github.com/cossorzano/scipion-pkpd

#    Install Linux (Ubuntu 18.04) requirements
#        (libreadline6 has changed to libreadline6-dev with respect with the original instructions)
sudo apt install gcc-5 g++-5 cmake openjdk-8-jdk
sudo apt install libxft-dev libssl-dev libxext-dev libxml2-dev
sudo apt install libreadline6-dev libquadmath0 libxslt1-dev libopenmpi-dev
sudo apt install openmpi-bin libxss-dev libgsl0-dev libx11-dev
sudo apt install gfortran libfreetype6-dev scons libfftw3-dev libopencv-dev curl git

#    Change Scipion configuration file
vi ~/git/scipion/config/scipion.conf
###    Change
#    MPI_LIBDIR = /usr/lib64/mpi/gcc/openmpi/lib
#    MPI_INCLUDE = /usr/lib64/mpi/gcc/openmpi/include
### WITH
#    MPI_LIBDIR = /usr/lib/x86_64-linux-gnu/openmpi/lib
#    MPI_INCLUDE = /usr/lib/x86_64-linux-gnu/openmpi/include

#    Configure
cd ~/git/scipion
./scipion config
./scipion install -j 10    # 10 is the number of threads used

### (about 10 minutes doing things)
~/git/scipion/scipion
#    install Xmipp to get full functionality.
#    Configuration->Plugins->scipion-em-xmipp in Scipion manager window (and ALL )

ln -s ~/git/scipion-pkpd/pkpd ~/git/scipion/software/lib/python2.7/site-packages
./scipion python -m pip install openpyxl
./scipion python -m pip install scipy==1.2.3
```