### MXE einrichten
Installieren Sie bitte MXE auf ihren System. Beachten Sie dazu auch die Hinweise auf der MXE Homepage.

[MXE Introduction](http://mxe.cc/#introduction)

##### Bitte das letzte offizielle stable-build auschecken ! (build-2017-02-11). Es gibt noch Probleme mit dem aktuellen MXE Snapshot !

Folgende Bibliotheken müssen unter MXE bereitstehen ...
* qt
* sdl2
* sdl2_image
* ffmpeg
* quazip (in dieser MXE Version muss es von Hand kompiliert werden. Macht das mxe_install.sh selbstständig.)

### >>> "mxe_install.sh" hilft dir ...
Damit man nicht alles von Hand installieren muss habe ich deshalb ein Bashscript erstellt (mxe_install.sh).
Mann kann es in der Konsole direkt unter emu64 ausführen. Es wird im Homeverzeichnis des aktuelle Users ein neues Verzeichnis "mxe" erstellt. Es werden alle i686 + x86_64 Static Lib erstellt die Emu64 benötigt. Nach einiger Zeit ist dann alles fertig und Emu64 Win kann kompiliert werden.

### Nun kann Emu64 erstellt werden
Ich empfehle es, das mit dem bei gelegten Skript zu erledigen. Es kompiliert, stellt die Daten zusammen und komprimiert ein fertiges 7zip Archiv zusammen. Zusätzlich zu MXE wird also noch 7zip benötigt.

Hier zeige ich am Beispiel wie das Skript benutzt wird. MXE liegt dazu im Homeverzeichnis des Users
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
git checkout 5.0.16
./crossbuild-win-releases.sh ~/mxe
```
Nachdem dann alles erstellt wurde, befindet sich in emu64 ein neues Verzeichnis 'public_release'. Darin befinden sich die beiden Emu64 Versionen (x32/x64) als 7zip.

Easy .. !

### Und hier das ganze von Hand (Hier eine 64Bit Static Version)
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
git checkout 5.0.16
mkdir build-win-x64
cd build-win-x64
[mxe_pfad]/usr/bin/x86_64-w64-mingw32.static-cmake .. -DCMAKE_INSTALL_PREFIX=../install-win-x64 -DWIN32_STATIC_BUILD=TRUE
make -j8
make install
```
Für [mxe_pfad] muss der Ort stehen wo ihr euer MXE abgelegt habt.
Nach 'make install' befindet sich neben dem build-win-x64 noch ein weiteres Verzeichnis Namens 'emu64-win-x64' im emu64 Verzeichnis. Hier befindet sich eine Lauffähige Emu64 Version, die auch so weitergegeben werden kann.