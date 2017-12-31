### Diese Seite befindet sich noch im Aufbau
Installieren Sie alle folgende Pakete ...

```bash
apt install


    qt-sdk
    git
    cmake
    libsdl2-dev
    libsdl2-image-dev
    libquazip-dev
    libpng-dev
    libavcodec-dev
    libavutil-dev
    libswresample-dev
    libavformat-dev
    libswscale-dev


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