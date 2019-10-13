Download Qt everywhere
```
https://download.qt.io/archive/qt/5.12/5.12.5/single/qt-everywhere-src-5.12.5.tar.xz
```

Uncompressed Qt everywhere
```
tar xf qt-everywhere-src-5.12.5.tar.xz
```

Go in the uncompressed folder
```
cd qt-everywhere-src-5.12.5
```

Configure the build
```
./configure -nomake examples -nomake tests
```
Build
```
make
```

Install
```
sudo make install
```

Set the Environment Variables
```
PATH=/usr/local/Qt-5.12.5/bin:$PATH
export PATH
```

Reference : https://doc.qt.io/qt-5/linux-building.html