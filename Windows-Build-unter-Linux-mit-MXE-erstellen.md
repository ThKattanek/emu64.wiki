# Diese Seite befindet sich noch im Aufbau !!
Installieren Sie bitte MXE auf ihren System. Beachten Sie dazu auch die Hinweise auf der MXE Homepage.

[MXE Introduction](http://mxe.cc/#introduction)

##### Bitte das letzte offizielle stable-build auschecken ! (build-2017-02-11). Es gibt noch Probleme mit dem aktuellen MXE Snapshot !

```bash
cd ~
git clone https://github.com/mxe/mxe.git
cd mxe
git checkout tags/build-2017-02-11
make download-qt download-sdl2 download-sdl2_image download-ffmpeg -j4
make MXE_TARGETS='i686-w64-mingw32.static' qt sdl2 sdl2_image ffmpeg -j 4 JOBS=2
```
Folgende Bibliotheken müssen unter MXE bereitstehen ...
* qt
* sdl2
* sdl2_image
* quazip (Hinweis unten beachten !!)
* ffmpeg

### Hinweis bei QUAZIP !!
In der Standardversion von quazip im MXE wird eine Version für qt5 erstellt. Somit wird dann auch Qt5Core.dll benötigt. Um dieses zu unterbinden und quazip mit Qt4 zu benutzen muss, vor dem erstellen, folgende Datei angepasst werden.

[mxe_pfad]/src/quazip.mk
```bash
[ALT] $(PKG)_DEPS     := cc qtbase zlib
[NEU] $(PKG)_DEPS     := cc qt zlib
```
sowie
```bash
[ALT] cd '$(BUILD_DIR)' && '$(PREFIX)/$(TARGET)/qt5/bin/qmake' '$(SOURCE_DIR)' \
[NEU] cd '$(BUILD_DIR)' && '$(PREFIX)/$(TARGET)/qt/bin/qmake' '$(SOURCE_DIR)' \
```
Erst danach quazip mit MXE erstellen.

### Nun kann Emu64 erstellt werden
Ich empfehle es, das mit dem bei gelegten Skript zu erledigen. Es kompiliert, stellt die Daten zusammen und komprimiert ein fertiges 7zip Archiv zusammen. Zusätzlich zu MXE wird also noch 7zip benötigt.

Hier zeige ich am Beispiel wie das Skript benutzt wird. MXE liegt dazu im Homeverzeichnis des Users
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
./crossbuild-win-releases.sh ~/MXE
```
Nachdem dann alles erstellt wurde, befindet sich in emu64 ein neues Verzeichnis 'public_release'. Darin befinden sich die beiden Emu64 Versionen (x32/x64) als 7zip.

Easy .. !

### Und hier das ganze von Hand (Hier eine 64Bit Static Version)
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
mkdir build-win-x64
cd build-win-x64
[mxe_pfad]/usr/bin/x86_64-w64-mingw32.static-cmake .. -DCMAKE_INSTALL_PREFIX=./emu64_win_x64 -DWIN32_STATIC_BUILD=TRUE
make -j8
make install
```
Für [mxe_pfad] muss der Ort stehen wo ihr euer MXE abgelegt habt.
Nach 'make install' befindet sich im build Verzeichnis ein weiteres Verzeichnis namens 'emu64-win-x64'.
Hier befindet sich eine Lauffähige Emu64 Version, die auch so weitergegeben werden kann.

Folgende cmake Varianten kann man mit MXE verwenden.
* i686-w64-mingw32.shared-cmake    32Bit Version mit dynamisch gelinkten Bibliotheken
* x86_64-w64-mingw32.shared-cmake  64Bit Version mit dynamisch gelinkten Bibliotheken
* i686-w64-mingw32.static-cmake    32Bit Version mit statisch gelinkten Bibliotheken
* x86_64-w64-mingw32.static-cmake  64Bit Version mit statisch gelinkten Bibliotheken

Wichtig !! Bei den dynamisch gelinkten Bibliotheken müssen noch die DLL's ins 'emu64-win-x64' Verzeichnis kopiert werden.
