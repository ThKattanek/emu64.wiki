Installieren Sie alle folgende Pakete ...

```bash
apt install build-essential git qttools5-dev qt5-default libsdl2-dev libsdl2-image-dev libpng-dev libavcodec-dev libavutil-dev libswresample-dev libavformat-dev libswscale-dev libquazip5-dev
```
Nun kann Emu64 runtergeladen, kompiliert und installiert werden ...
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