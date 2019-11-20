## Terminology

* Host : the system that will cross compile
* Target : the system that cross-compiled code will run on

## Acknowledgement

This procedure was validated with : 
* Host Ubuntu 18.04 
* Target :  Jetson TX2
* Jetpack : 4.2.2

## Installing the Jetpack on the Jetson TX2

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

## Install Dependencies on the Jetson TX2

On the target :

1. Get the repository

       cd /home/nvidia
       git clone https://github.com/introlab/rendezvous.git
       cd rendezvous/

2. Install required libraries, headers and services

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
          chmod +x scripts/odas_setup.sh
          ./scripts/odas_setup.sh

    - Yolov3

          chmod +x scripts/yolo_setup.sh
          ./scripts/yolo_setup.sh

    - V4l2loopback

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

### Cross-Compile Qt Library

On the target :

1. Setup GLES

       mkdir /home/nvidia/GLES
       cd /home/nvidia/GLES
       apt-get download libgles2-mesa-dev
       ar x libgles2*.deb
       tar -xvf data.tar.xz
       cd /home/nvidia/GLES/usr/include
       sudo cp -r GLES2 GLES3 /usr/include

2. Setup EGL
       
       mkdir /home/nvidia/EGL
       cd /home/nvidia/EGL
       apt-get download libegl1-mesa-dev
       ar x libegl1*.deb
       tar -xvf data.tar.xz
       cd /home/nvidia/EGL/usr/include
       sudo cp -r EGL KHR /usr/include

3. Perpare Qt directory

       mkdir /usr/local/qt5
       sudo chown nvidia /usr/local/qt5

On the host :