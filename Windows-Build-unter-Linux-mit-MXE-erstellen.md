### Diese Seite befindet sich noch im Aufbau
Installieren Sie bitte MXE auf ihr System. Folgen Sie dazu den Anweisungen auf der MXE Homepage ...

[MXE Introduction](http://mxe.cc/#introduction)

Beispiel wie man MXE installieren kann ...
```bash
cd ~
git clone https://github.com/mxe/mxe.git
cd mxe
make MXE_TARGETS='x86_64-w64-mingw32.static i686-w64-mingw32.static x86_64-w64-mingw32.shared i686-w64-mingw32.shared' gcc -j 4 JOBS=2
```
Alle Bibliotheken werden Analog erstellt. Also statt gcc einfach den Namen der Bibliothek einsetzen.

Folgende Bibliotheken müssen unter MXE bereitstehen ...
* gcc
* qt
* sdl2
* sdl2_image
* quazip
* libpng
* ffmpeg

Nun kann Emu64 für Windows kompiliert werden ...
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
mkdir build
cd build
[mxe_pfad]/usr/bin/x86_64-w64-mingw32.shared-cmake ..
make
```
Für [mxe_pfad] muss der Ort stehen wo ihr euer MXE abgelegt habt.
Folgende cmake Varianten kann man mit MXE verwenden.
* i686-w64-mingw32.shared-cmake    32Bit Version mir Dynamischen Bibliotheken
* x86_64-w64-mingw32.shared-cmake  64Bit Version mir Dynamischen Bibliotheken
* i686-w64-mingw32.static-cmake    32Bit Version mir Statischen Bibliotheken
* x86_64-w64-mingw32.static-cmake  64Bit Version mir Statischen Bibliotheken
