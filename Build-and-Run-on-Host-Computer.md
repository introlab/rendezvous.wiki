## Prerequisites

- Ubuntu 18.04.3 LTS (Bionic Beaver)
- Secure boot is disabled (You can disable secure boot in the system BIOS)

## 1 - Update Ubuntu

Make sure ubuntu is up to date

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt autoremove

## 2 - Qt 5.12.5

    sudo apt install libgl1-mesa-dev

Download the latest version of qt online installer : https://download.qt.io/archive/online_installers/3.1/

Make the installer runnable

    chmod +x ./qt-unified-linux-x64-3.1.1-online.run

Run the installer

    ./qt-unified-linux-x64-3.1.1-online.run

Select `Qt 5.12.5` then start the installation


## 3 - Get the repository

    git clone https://github.com/introlab/rendezvous.git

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

## 5 - Build and Run

### Kits

From qtcreator, open the `Options` window via `Tools/Options...`

In `Kits`, make sure the default kit has the following :

- Compiler C : GCC(C, x86 64bit in /usr/bin)
- Compiler C++ : GCC(C++, x86 64bit in /usr/bin)
- Debugger : System GDC at /usr/bin/gdb
- Qt version : Qt 5.12.5 GCC 64bit

### Project Configuration

Open `steno.pro` project via `File/Open File or Project...` (You can find the `steno.pro` file in the `steno` folder). Make sure something like `Desktop Qt 5.12.5 GCC 64 bit` is selected, then click `Configure Project`.

### Shadow Build

Go to `Projects`, and make sure to uncheck `Shadow build` for every build configuration (`Debug`, `Release` and `Profile`).

### Compile
Launch `Run qmake`, then `Build` and finally `Run`.

> NOTE : You can find the command that qtcreator launchs to build and run from `Projects/Build Steps`

## 6 - Notes

### Speech-to-text transcription feature

To use this feature with the deployed API, ask a dev for a client certificate. Or run your own instance locally.
