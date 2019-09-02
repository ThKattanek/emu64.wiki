Installieren Sie alle folgende Pakete ...

```bash
apt install build-essential
apt install git
apt install qttools5-dev
apt install qt5-default
apt install libsdl2-dev
apt install libsdl2-image-dev
apt install libpng-dev
apt install libavcodec-dev
apt install libavutil-dev
apt install libswresample-dev
apt install libavformat-dev
apt install libswscale-dev
apt install libquazip5-dev
```
Nun kann Emu64 kompiliert und installiert werden ...
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
git checkout 5.0.17
mkdir build
cd build
lrelease ../src/src.pro
qmake .. PREFIX="/usr/local"
make
sudo make install
```
```bash
make -j8
```
Hier werden dann 8 Threads benutzt was bei Multikernprozessoren sehr viel Sinn macht und den Buildprozess erheblich beschleunigt.