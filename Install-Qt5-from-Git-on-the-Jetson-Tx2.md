## Prerequisites
### Build essentials
```
sudo apt-get install build-essential perl python git
```

### Libxcb
```
sudo apt-get install '^libxcb.*-dev' libx11-xcb-dev libglu1-mesa-dev libxrender-dev libxi-dev
```

### Qt WebEngine
```
sudo apt-get install libssl-dev libxcursor-dev libxcomposite-dev libxdamage-dev libxrandr-dev libdbus-1-dev libfontconfig1-dev libcap-dev libxtst-dev libpulse-dev libudev-dev libpci-dev libnss3-dev libasound2-dev libxss-dev libegl1-mesa-dev gperf bison
```

### Qt Multimedia
```
sudo apt-get install libasound2-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev
```

## Initialize the source code
Get the repository
```
git clone git://code.qt.io/qt/qt5.git
```

Go in the repository
```
cd qt5
```

Checkout qt version
```
git checkout 5.12
```

Initialize the repository
```
perl init-repository
```

## Build
Configure the build
```
./configure -opensource -prefix /opt/Qt5.12/
```

Build Qt
```
make -j6
```