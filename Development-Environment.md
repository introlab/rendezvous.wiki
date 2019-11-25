## Introduction
This wiki page explains how to setup the development environment in order to cross-compile the Steno application from scratch. The target is the Jetson TX2, and the host computer is Ubuntu 18.04.

## Traget and Host Computer Procedure
1. Install NVIDIA Jetpack SDK on the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Install-NVIDIA-JetPack-SDK-on-the-Jetson-TX2) page.
2. Configure the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Configure-the-Jetson-TX2) page.
3. Cross-compile the Qt library on the host computer for the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-Qt-Library) page.
4. Cross-compile the Steno application on the host computer for the target with QtCreator. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-with-QtCreator) page.

## Host Computer Only Procedure
1. Install CUDA on the host computer. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Install-CUDA-with-NVIDIA-SDK-Manager) page.
2. Cross-compile the Qt library on the host computer for the target. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-Qt-Library) page.
3. Cross-compile the Steno application on the host computer for the target with QtCreator. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-with-QtCreator) page.

## References