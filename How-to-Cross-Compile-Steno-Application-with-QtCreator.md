## Introduction
This wiki page explains how to cross-compile the Steno app on host computer for target with QtCreator.

## Prerequisits
The target must have the NVIDIA Jetpack SDK installed. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Install-NVIDIA-JetPack-SDK-on-the-Jetson-TX2) page.

The target must be configured. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Configure-the-Jetson-TX2) page.

The host computer must have cross-compiled Qt. See [wiki](https://github.com/introlab/rendezvous/wiki/How-to-Cross-Compile-Qt-Library) page.

## Procedure

1. Install QtCreator

       sudo apt-get install qtcreator

2. Open QtCreator
![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_1.png)

3. Open **Options** window via **Tools/Options...** then go to **Kits** options

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_2.png)

4. In **Qt Versions** tab press **Add...** and find qmake executable from cross-compiled Qt

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_3.png)

5. In **Compilers** tab press **Add/GCC/C** and find GCC compiler from linaro tool chain

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_4.png)

6. In **Compilers** tab press **Add/GCC/C++** and find G++ compiler from linaro tool chain

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_5.png)

7. In **Debuggers** tab press **Add** and set **Path** to GDB debugger from linaro tool chain

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_6.png)

8. Press **Apply** to save changes

9. Go to **Devices** Options
![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_7.png)

9. Select **Add...**

10. In **Device Configuration Wizard Selection**, select Generic Linux Device and press **Start Wizard**

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_8.png)

11. Give a name to the configuration, set the IP address of the target, set the username to log into and press **Next >** 

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_9.png)

12. Press **Create New Key Pair**, **Deploy Pulbic Key** and  **Next >**

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_10.png)

13. Press **Finish** to finalize device creation

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_11.png)

14. **Device Test** should look like this

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_12.png)

15. The newly created device should look like this

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_13.png)

16. Go to **Kits** Options and select **Kits** tab

17. Press **Add** to create a new kit for the target. The configuration of the kit should look like this.

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt_14.png)

18. Select **Apply** to save changes then **Ok**

19. Open *steno.pro* project file

20. In the **Configure Project** select target kit and press **Configure Project**

![](https://github.com/introlab/rendezvous/blob/master/screenshots/qt-15.png)

21. In **Projects**, make sure **Shadow build** is disable

22. In *steno.pro* uncomment line 6 to compile for the target
> target = jetson_tx2

23. To build right click on the root folder and select **Rebuild**

24. To deploy on the target right click on the root folder and select  **Deploy** 
