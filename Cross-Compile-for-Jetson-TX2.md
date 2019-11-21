## Terminology

* Host : the system that will cross compile
* Target : the system that cross-compiled code will run on

## Acknowledgement

Tested with following versions
* Host : Ubuntu 18.04 
* Target : Jetson TX2
* Jetpack 4.2.2
* Qt 5.12.5
* GCC Linaro 7.4.1 x86_64 aarch64 linux-gnu

## Installing Jetpack on the Jetson TX2

On the host:
1. Download [SDX Manager for Jetpack 4.2.2](https://developer.nvidia.com/embedded/jetpack-archive)

2. Install the SDX Manager

3. Open the SDX Manager and login with your Nvidia account
![](https://github.com/introlab/rendezvous/blob/master/screenshots/sdk_manager_1.png)

4. Change **Target Hardware** to **Jetson TX2**
![](https://github.com/introlab/rendezvous/blob/master/screenshots/sdk_manager_2.png)

5. Make sure that **Jetson OS** and **Jetson SDK Components** are selected, accept the terms and conditions
![](https://github.com/introlab/rendezvous/blob/master/screenshots/sdk_manager_3.png)

6. Wait for **SDX Manager is about to flash your Jetson TX2** screen to appear

7. Connect the host computer to the Micro-B USB connector on the target

8. Set the device USB Recovery Mode to **Automatic Setup**

9. Fill **IP Address**, **Username** and **Password**, then select **Flash**
![](https://github.com/introlab/rendezvous/blob/master/screenshots/sdk_manager_4.png)

On the target :

10. Wait for Ubuntu **System configuration wizard** screen on the target

11. Complete the Ubuntu **System configuration wizard** on the target

12. Wait for OS login screen

13. Update the target system 

        sudo apt-get update
        sudo apt-get upgrade
        sudo apt autoremove
        sudo reboot

On the host :

14. In the **Install SDX compinents on your Jetson TX2**, make sure **IP Address**, **Username** and **Password** are valid, then select **Install**
![](https://github.com/introlab/rendezvous/blob/master/screenshots/sdk_manager_5.png)

15. Wait for installation to complete, then select **Finish and exit**
![](https://github.com/introlab/rendezvous/blob/master/screenshots/sdk_manager_6.png)

## Install Dependencies

On the target :

- Qt

      sudo apt-get install '.*libxcb.*' libxrender-dev libxi-dev libfontconfig1-dev libudev-dev libxkbcommon-dev

- SSL

      sudo apt-get install libssl-dev

- GStreamer

      sudo apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio

- CMake and GCC

      sudo apt-get install cmake build-essential

- FFmpeg and Pulse Audio

      sudo apt-get install ffmpeg libpulse-dev

- ODAS

      sudo apt-get install libfftw3-dev libconfig-dev libasound2-dev

- GLES

      mkdir $HOME/GLES
      cd $HOME/GLES
      apt-get download libgles2-mesa-dev
      ar x libgles2*.deb
      tar -xvf data.tar.xz
      cd $HOME/GLES/usr/include
      sudo cp -r GLES2 GLES3 /usr/include

- EGL
      
      mkdir $HOME/EGL
      cd $HOME/EGL
      apt-get download libegl1-mesa-dev
      ar x libegl1*.deb
      tar -xvf data.tar.xz
      cd /$HOME/EGL/usr/include
      sudo cp -r EGL /usr/include

On the host : 

    sudo apt install libgl1-mesa-dev qtcreator

## Compile Qt

On the target :

1. Perpare Qt directory

       sudo mkdir /usr/local/qt5
       sudo chown nvidia /usr/local/qt5

On the host :

2. Prepare working folder

       sudo mkdir /opt/tx2
    
3. Copy some parts of target root file system(rootfs)

       sudo mkdir /opt/tx2/rootfs
       cd /opt/tx2/rootfs

       sudo rsync -avz -e ssh nvidia@target_ip:/lib/aarch64-linux-gnu lib
       sudo rsync -avz -e ssh nvidia@target_ip:/usr/include usr
       sudo rsync -avz -e ssh nvidia@target_ip:/usr/lib usr
       sudo rsync -avz -e ssh nvidia@target_ip:/usr/lib/aarch64-linux-gnu usr
       
       cd /opt/tx2/rootfs/usr
       sudo mkdir -p local/cuda-10.0/include/
       sudo mkdir -p local/cuda-10.0/lib64/
       sudo rsync -avz -e ssh nvidia@target_ip:/local/cuda-10.0/include/ local/cuda-10.0/include/
       sudo rsync -avz -e ssh nvidia@target_ip:/local/cuda-10.0/lib64/ local/cuda-10.0/lib64/


4. Fix symbolic links contained in the rootfs folder

       cd /opt/tx2/rootfs
       git clone https://github.com/alpqr/fixsymlinks_tx1
       cd fixsymlinks_tx1/
       chmod +x ./fixsymlinks.sh
       sudo ./fixsymlinks.sh /opt/tx2/rootfs

5. Download linaro toolchain [7.4.1](https://releases.linaro.org/components/toolchain/binaries/latest-7/aarch64-linux-gnu/runtime-gcc-linaro-7.4.1-2019.02-aarch64-linux-gnu.tar.xz), move the downloaded archive and unpack

       mv $HOME/Downloads/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu.tar.xz /opt/tx2
       cd /opt/tx2
       tar -xvf gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu.tar.xz

6. Download qt-everywhere [5.12.6](https://download.qt.io/archive/qt/5.12/5.12.6/single/qt-everywhere-src-5.12.6.tar.xz), move the downloaded archive and unpack

       mv $HOME/Downloads/qt-everywhere-src-5.12.6.tar.xz /opt/tx2
       cd /opt/tx2
       sudo tar xvf qt-everywhere-src-5.12.6.tar.xz      

7. Comment out the line 29, in file **/opt/tx2/qt-everywhere-src-5.12.6/qtbase/mkspecs/devices/linux-jetson-tx1-g++/qmake.conf**

       include(../common/linux_device_pre.conf)
      
       QMAKE_INCDIR_POST += \
       #    $$[QT_SYSROOT]/usr/include \
       $$[QT_SYSROOT]/usr/include/aarch64-linux-gnu
      
       QMAKE_LIBDIR_POST += \

8. Configure the build

         cd /opt/tx2/qt-everywhere-src-5.12.6

         ./configure -shared -c++std c++14 \
         -opensource -release --confirm-license -no-pkg-config \
         -device linux-jetson-tx1-g++ \
         -device-option CROSS_COMPILE=/opt/tx2/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu- \
         -sysroot /opt/tx2/rootfs \
         -nomake examples -nomake tests \
         -prefix /usr/local/qt5 \
         -extprefix /opt/tx2/qt5 \
         -hostprefix /opt/tx2/qt5-host \
         -skip webview -skip qtwebengine

9. Build

         cd /opt/tx2/qt-everywhere-src-5.12.6
         sudo make -j8
         sudo make install

10. Copy Qt library to target

         cd /opt/tx2/
         scp -r qt5 nvidia@target_ip:/usr/local

## Setup Cross-Compiling Kit on QtCreator

1. Go to **Kit** via **Tools/Options...**

2. In **QtVersions** tab, select **Add...** and find qmake executable in **/opt/tx2/qt5-host/bin/qmake**

      

## Compile the Project

On the target :

1. Get the repository

       cd $HOME/
       git clone https://github.com/introlab/rendezvous.git
       cd rendezvous/

2. Setup ODAS

       chmod +x scripts/odas_setup.sh
       ./scripts/odas_setup.sh

3. Setup Yolov3

       chmod +x scripts/yolo_setup.sh
       ./scripts/yolo_setup.sh

4. Setup V4l2loopback

       git clone https://github.com/umlaeute/v4l2loopback.git
       cd v4l2loopback/
       make && sudo make install
       sudo depmod -a
       cd ..

    Automate v4l2loopback device creation at boot

       chmod +x ./scripts/StenoCam/stenocam-creation.sh
       chmod +x ./scripts/StenoCam/automation.sh
       sudo ./scripts/StenoCam/automation.sh

    To make sure the created service is running, reboot then check status

       service stenocam status

    > NOTE : To remove a v4l2loopback device

       sudo rmmod v4l2loopback


## References
- http://gaiger-programming.blogspot.com/2019/07/cross-compile-qt-libraries-for-nvidia.html