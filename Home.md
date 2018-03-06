# Emu64 Development Snapshot (DE / EN)

## Wichtig ! Bitte unbedingt lesen ! ##
Hier findest du immer den aktuellen Entwicklungsstand des Emu64. Das sind aber keine offiziellen und keine getesteten Versionen, jedoch stets auf dem aktuellen Entwicklungsstand. Für diese Snapshots hier wird es auch meinerseits keinen Support geben, dafür gibt es die offiziellen Emu64 Versionen und das Forum. Wer auf Nummer sicher gehen will benutzt bitte die offiziellen Versionen von [emu64-projekt.de][]. Fehlermeldungen und Verbesserungsvorschläge für diese Snapshots können Sie hier, unter Issues / Tickets (Issue-Tracking-System) einstellen und sind erwünscht und nötig. Diese fließen dann auch kurzfristig mit in den nächsten Snapshots mit ein, und somit auch in eine neue offizielle Emu64 Version. Es wird keine Rubrik für diese Versionen hier, im Emu64 Forum geben. Das offizielle Emu64 Forum ist Ausschließlich für getestete und offizielle Versionen.

[emu64-projekt.de]: http://www.emu64-projekt.de

## Version 5.0.15
Update: 02.04.2017

## Änderungen:

- Emu64 hat nun WIP Support in der VICE Testsuite. Danke an Groepaz vom VICE-Team
  [https://sourceforge.net/p/vice-emu/code/HEAD/tree/testprogs/testbench][VICE-TEST]
- PNG als Screenshotformat hinzugefügt
- Pepto Palette hinzugefügt
- WARP Modus hinzugefügt (Option in C64Speed Fenster oder als Kommandozeilen-Option)
- Verarbeitung von Kommandozeilen-Optionen in Emu64 eingebaut
- Neue Kommandozeilen-Option: --nosplash (Der SplashScreen wird beim Start nicht angezeigt.)
- Neue Kommandozeilen-Option: -a, --autostart <Dateiname> (Lädt ein C64 Programm (prg,t00 ...) und startet es gleich.)
- Neue Kommandozeilen-Option: -m, --mount-disk <laufwerksnummer> <Dateiname> (Mountet ein Diskimage. Die Laufwerksnummer muss zwischen 8 und 11 liegen.)
- Neue Kommandozeilen-Option: --mount-crt <Dateiname> (Steckt ein Modulimage in den Expansionport ein.)
- Neue Kommandozeilen-Option: --umount-crt (Entfernt ein Modulimage aus dem Expansionsport.)
- Neue Kommandozeilen-Option: -r, --soft-reset (Führt einen Soft Reset durch.)
- Neue Kommandozeilen-Option: -R, --hard-reset (Führt einen Hard Reset durch.)
- Neue Kommandozeilen-Option: --warp (Aktiviert den WarpMode. (Maximum C64 Speed / kein Sound))
- Neue Kommandozeilen-Option: --poke64 <Adresse (0-65535)> <Wert (0-255)> (Schreibt ein Byte an eine C64 Adresse.)
- Neue Kommandozeilen-Option: --limitcycles <nZyklen> (Beendet den Emulator nach nZyklen mit Exitcode 1.)
- Neue Kommandozeilen-Option: --exitscreenshot <Dateiname> (Speichert vor dem beenden noch ein Screenshot als png.)
- Neue Kommandozeilen-Option: --debugcart (Beendet den Emu64 bei einem Schreibzugriff auf $d7ff und gibt den Wert als Exitcode zurück.)
- Neue Kommandozeilen-Option: --multiple-instance (Ermöglicht das starten mehrerer Emu64 Instanzen.)
- Neue Kommandozeilen-Option: --reset-ini (Setzt die emu64.ini zurück. (Alle bisherigen Einstellungen gehen verloren!))
- Neue Kommandozeilen-Option: -?, --help (Ein Hilfe Text wird angezeigt und Emu64 wird nicht gestartet.)
- Neue Kommandozeilen-Option: --version (Zeigt die aktuelle Emu64 Versionsnummer an.)
- BUGFIX#xx: Die Logdatei wird nun immer geschrieben, auch bei einem Absturz
- BUGFIX#90: Emu64 Absturz (Zufällig) wenn kein Disk Image eingelegt war
- BUGFIX#97: Bei D64 Images wo in der BAM (18/0) ungültige Werte stehen wird für das Directory 18/1 angenommen

## Installations Anleitung:

## Windows (ZIP Archiv)
Das Archiv einfach entpacken und die emu64.exe anklicken um Emu64 zu starten. Das Paket enthält alle benötigten DLL's um unter Windows zu laufen.
(Getestet unter Windows7-x32 und Windows10-x64). Ihr könnt euch eine Verknüpfung auf dem Desktop oder dem Startmenü erzeugen.

## Linux
[Ein entsprechendes Video dazu findet ihr hier.][video_tut_001]

### DEB Paket (z.B. für Debian/Ubuntu/Mint)

####1. Variante

```
#!bash

apt install ./emu64_5.0.15-0_i386.deb

```

####2. Variante

```
#!bash

dpkg -i emu64_5.0.15-0_i386.deb
apt-get -f install

```
### RPM Paket (z.B. für Fedora/openSUSE)

####1. Variante

```
#!bash

yum install emu64-5.0.15-1.i386.rpm

```

####2. Variante

```
#!bash

zypper in emu64-5.0.15-1.i386.rpm

```

### TGZ Paket (Slackware)


## Downloads Windows:
[Windows x32],  [Windows x64]

## Downloads Linux:
[Linux DEB i386],  [Linux DEB amd64]

[Linux RPM i386],  [Linux RPM x86_64]

[Linux TGZ i386],  [Linux TGZ amd64]
 
## Download Lizenzen:
[LGPL Lizenz Deutsch][LGPL DE], [LGPL licence english][LGPL EN] 


[Windows x32]: http://emu64-projekt.de/dev_snapshot/emu64_5.0.15_win_x32.zip
[Windows x64]: http://emu64-projekt.de/dev_snapshot/emu64_5.0.15_win_x64.zip
[Linux DEB i386]: http://emu64-projekt.de/dev_snapshot/emu64_5.0.15-0_i386.deb
[Linux DEB amd64]: http://emu64-projekt.de/dev_snapshot/emu64_5.0.15-0_amd64.deb
[Linux RPM i386]: http://emu64-projekt.de/dev_snapshot/emu64-5.0.15-1.i386.rpm
[Linux RPM x86_64]: http://emu64-projekt.de/dev_snapshot/emu64-5.0.15-1.x86_64.rpm
[Linux TGZ i386]: http://emu64-projekt.de/dev_snapshot/emu64-5.0.15_i386.tgz
[Linux TGZ amd64]: http://emu64-projekt.de/dev_snapshot/emu64-5.0.15_amd64.tgz
[LGPL DE]: http://emu64-projekt.de/dev_snapshot/lizenz.pdf
[LGPL EN]: http://emu64-projekt.de/dev_snapshot/license.pdf

[VICE-TEST]: https://sourceforge.net/p/vice-emu/code/HEAD/tree/testprogs/testbench

[video_tut_001]: https://youtu.be/v3-ZwNweWDE

Viel Spaß ...

Thorsten Kattanek

```
```
