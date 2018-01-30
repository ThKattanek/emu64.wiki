### Diese Seite befindet sich noch im Aufbau
Installieren Sie bitte MXE auf ihren System. Folgen Sie dazu den Anweisungen auf der MXE Homepage ...

[MXE Introduction](http://mxe.cc/#introduction)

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

Beispiel wie man MXE für eine 32Bit static binary installieren kann (inkl. aller benötigten libraries)
```bash
cd ~
git clone https://github.com/mxe/mxe.git
cd mxe
make MXE_TARGETS='i686-w64-mingw32.static' qt sdl2 sdl2_image quazip ffmpeg -j 4 JOBS=2
```

Nun kann Emu64 für Windows kompiliert werden (Hier eine 64Bit Static Version)
```bash
cd ~
git clone https://github.com/ThKattanek/emu64.git
cd emu64
mkdir build-win-x64
cd build-win-x64
[mxe_pfad]/usr/bin/x86_64-w64-mingw32.static-cmake .. -DCMAKE_INSTALL_PREFIX=./install-win-x64 -DWIN32_STATIC_BUILD=TRUE
make -j8
make install
```
Für [mxe_pfad] muss der Ort stehen wo ihr euer MXE abgelegt habt.
Nach 'make install' befindet sich im build Verzeichnis ein weiteres Verzeichnis namens 'install-win-x64'.
Hier befindet sich eine Lauffähige Emu64 Version, die auch so weitergegeben werden kann.

Folgende cmake Varianten kann man mit MXE verwenden.
* i686-w64-mingw32.shared-cmake    32Bit Version mit dynamisch gelinkten Bibliotheken
* x86_64-w64-mingw32.shared-cmake  64Bit Version mit dynamisch gelinkten Bibliotheken
* i686-w64-mingw32.static-cmake    32Bit Version mit statisch gelinkten Bibliotheken
* x86_64-w64-mingw32.static-cmake  64Bit Version mit statisch gelinkten Bibliotheken

Wichtig !! Bei den dynamisch gelinkten Bibliotheken müssen noch die DLL's ins 'install' Verzeichnis kopiert werden.
