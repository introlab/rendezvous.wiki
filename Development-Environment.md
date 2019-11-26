## Introduction
This wiki page explains how to setup the development environment in order to build and run the Steno application from scratch.
 
The target is the Jetson TX2, and the host computer is Ubuntu 18.04.
 
If you are starting from zero see section [Target and Host Computer](https://github.com/introlab/rendezvous/wiki/Development-Environment/#target-and-host-computer).

## Procedures

### Target and Host Computer
This section explains how to setup the cross-compiling environment on the target and the host computer. If you are starting from scratch, this is it!

1. Install NVIDIA Jetpack SDK on the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Install-NVIDIA-JetPack-SDK-on-the-Jetson-TX2) page.
2. Configure the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Configure-the-Jetson-TX2) page.
3. Cross-compile the Qt library on the host computer for the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-Qt-Library) page.
4. Cross-compile the Steno application on the host computer for the target with QtCreator. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-with-QtCreator) page.

### Host Computer Only
This section explains how to setup the cross-compiling environment on the host computer only. This section required a configured target. If it's not the case see section [Target and Host Computer](https://github.com/introlab/rendezvous/wiki/Development-Environment/#target-and-host-computer).

1. Install CUDA on the host computer. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Install-CUDA-with-NVIDIA-SDK-Manager) page.
2. Cross-compile the Qt library on the host computer for the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-Qt-Library) page.
3. Cross-compile the Steno application on the host computer for the target with QtCreator. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-with-QtCreator) page.

### Build and Run on Target Only
This section explains how to build and run directly on the target.

1. Install NVIDIA Jetpack SDK on the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Install-NVIDIA-JetPack-SDK-on-the-Jetson-TX2) page.
2. Configure the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Configure-the-Jetson-TX2) page.

## References