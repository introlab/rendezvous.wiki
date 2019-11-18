## 1 - Jetpack
Download and install the SDK Manager for the JetPack 4.2.2 on your host: 
    https://developer.nvidia.com/embedded/jetpack-archive

Follow the guide to configure the Jetson via the SDK Manager:
    https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html

## 2 - Overclock 

Execute these commands:

    sudo cp overclock-jetson.sh /usr/bin/overclock-jetson.sh
    sudo chmod +x /usr/bin/overclock-jetson.sh

Create a service file (overclock-jetson.service):

    [Unit]
    Description=Overclock jetson.

    [Service]
    Type=idle
    ExecStart=/bin/bash /usr/bin/overclock-jetson.sh

    [Install]
    WantedBy=default.target

Execute these commands:

    sudo cp overclock-jetson.service /etc/systemd/system/overclock-jetson.service
    sudo chmod 644 /etc/systemd/system/overclock-jetson.service

Test your service:

    sudo systemctl start overclock-jetson.service
    sudo systemctl status overclock-jetson.service

If everything is ok, deploy the service:

    sudo systemctl enable overclock-jetson.service
    sudo reboot

## 3 - Get the repository

    git clone https://github.com/introlab/rendezvous.git

## 4 - Qt 5.12.5

### Requirements
Install platform plugin dependencies

    sudo apt-get install libfontconfig1-dev \
                         libfreetype6-dev \
                         libx11-dev \
                         libxext-dev \
                         libxfixes-dev \
                         libxi-dev \
                         libxrender-dev \
                         libxcb1-dev \
                         libx11-xcb-dev \
                         libxcb-glx0-dev \
                         libxkbcommon-x11-dev \
                         libgl1-mesa-dev

Install multimedia dependencies

    sudo apt-get install libgstreamer1.0-0 \
                        gstreamer1.0-plugins-base \
                        gstreamer1.0-plugins-good \
                        gstreamer1.0-plugins-bad \
                        gstreamer1.0-plugins-ugly \
                        gstreamer1.0-libav \
                        gstreamer1.0-doc \
                        gstreamer1.0-tools \
                        gstreamer1.0-x \
                        gstreamer1.0-alsa \
                        gstreamer1.0-gl \
                        gstreamer1.0-gtk3 \
                        gstreamer1.0-qt5 \
                        gstreamer1.0-pulseaudio \
                        gstreamer0.10-ffmpeg

### Download and unpacking the archive
Download qt-everywhere 5.12.5 : https://download.qt.io/archive/qt/5.12/5.12.5/single/qt-everywhere-src-5.12.5.tar.xz 

Move the download to dev/lib/ and unpack

    mv $HOME/Downloads/qt-everywhere-src-5.12.5.tar.xz dev/lib
    cd ~/dev/lib/
    tar xvf qt-everywhere-src-5.12.5.tar.xz

### Build the library

Configure Qt build

    cd qt-everywhere-src-5.12.5
    ./configure -prefix /opt/qt5 \
                -confirm-license \
                -opensource \
                -nomake examples \
	            -nomake tests \
                -skip qtwebengine

Create and install Qt (~2-3 hours)

    make -j6
    make install

## 4 - Dependencies
IMPORTANT : Make sure you are at the root of the repository for whole section

### CMake and GCC

    sudo apt-get install cmake build-essential

### FFmpeg and Pulse Audio

    sudo apt-get install ffmpeg libpulse-dev
 
### ODAS

    sudo apt-get install libfftw3-dev libconfig-dev libasound2-dev
    chmod +x scripts/odas_setup.sh
    ./scripts/odas_setup.sh

### Yolov3

    chmod +x scripts/yolo_setup.sh
    ./scripts/yolo_setup.sh

### V4l2loopback

Make sure secure boot is disabled. You can disable secure boot in the system BIOS.

    sudo apt-get install v4l2loopback-dkms

Automate v4l2loopback device creation at boot

    chmod +x ./scripts/StenoCam/stenocam-creation.sh
    chmod +x ./scripts/StenoCam/automation.sh
    sudo ./scripts/StenoCam/automation.sh

To make sure the created service is running, reboot then check status

    service stenocam status

> NOTE : If the service is not running, it's probably because secure boot was not disabled

> NOTE : To remove a v4l2loopback device

    sudo rmmod v4l2loopback

## References  

- https://doc.qt.io/qt-5/linux-building.html
- https://doc.qt.io/qt-5/linux-requirements.html

## 5 - Notes

### Speech-to-text transcription feature

To use this feature with the deployed API, ask a dev for a client certificate. Or run your own instance locally.