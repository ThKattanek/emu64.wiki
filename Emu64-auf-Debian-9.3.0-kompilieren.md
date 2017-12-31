### Diese Seite befindet sich noch im Aufbau
Installieren Sie alle folgende Pakete ...

```bash
apt install build-essential
apt install qt-sdk
apt install git
apt install cmake
apt install libsdl2-dev
apt install libsdl2-image-dev
apt install libquazip-dev
apt install libpng-dev
apt install libavcodec-dev
apt install libavutil-dev
apt install libswresample-dev
apt install libavformat-dev
apt install libswscale-dev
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