### Diese Seite befindet sich noch im Aufbau !!

Installieren Sie alle folgende Pakete ...

```bash
yum install git
yum install gcc-c++
yum install cmake
yum install qt4-devel
yum install SDL2-devel
yum install SDL2_image-devel
yum install quazip-devel
```
Es wird auch noch ffmpeg-devel benötigt dazu muss erst noch folgendes getan werden ...

```bash
sudo dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```
Jetzt kann ffmpeg-devel installiert werden ...
```bash
yum install ffmpeg-devel
```
Nun kann Emu64 kompiliert und installiert werden ...
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
make install
```
make kann auch mit folgendem Parameter aufgerufen werden
```bash
make -j8
```
Hier werden dann 8 Threads benutzt was bei Multikernprozessoren sehr viel Sinn macht und den Buildprozess erheblich beschleunigt.