#Konfiguration des Loggers
Alle nötigen Änderungen zum Konfigurieren des Loggers werden in der Datei `src/main.ino` gemacht.

### Ändern des Logintervalls
Um zu ändern, in welchen Zeitabständen geloggt werden soll, muss lediglich das Makro 
```c
#define LOG_INTERVAL_LENGTH_IN_MILLIS 1000
```
angepasst werden. Die `1000` ist die Zeit in Millisekunden, die zwischen den einzelnen Logpunkten vergeht. Dieser Wert kann beliebig angepasst werden (nur ganzzahlige Werte).

### Verbinden mit der Konsole
Für Einstellungen bezüglich der Konsole sind folgende Makros relevant:
```c
#define USE_SERIAL_PORT
#define WAIT_FOR_SERIAL_TO_CONNECT
```
Ist das erste Makro aktiv, wird der Serial Port initialisiert.

Ist das zweite Makro aktiv, wartet der Teensy solange, bis eine Verbindung mit der Konsole aufgebaut wurde und startet erst dann mit dem Programm. Das ist dann wichtig, wenn man auch sehen will, was ganz am Anfang auf die Konsole geschrieben wird. Wenn dieses Makro aktiv ist, muss auch das erste aktiv sein.

Es ist wichtig, dass diese beiden Makros deaktiviert sind, wenn das Programm eingesetzt werden soll, ohne dass die Konsole benötigt wird.

Um ein Makro zu deaktivieren, reicht es dieses auszukommentieren.

### Systemzeit aktualisieren
Um die Systemzeit aktualisieren zu können, müssen die Makros
```c
#define USE_SERIAL_PORT
#define WAIT_FOR_SERIAL_TO_CONNECT
#define UPDATE_TIME_FROM_USER
```
aktiv sein. 

Ist das der Fall und man hat sich mit der Konsole verbunden, erwartet einen die folgende Nachricht:

`Please enter the current timestamp (0 for skipping) and press f to finish input:`

Von nun an hat man 60 Sekunden Zeit, eine Eingabe zu machen, sonst fährt das Programm fort, ohne die Zeit aktualisiert zu haben. Als Eingabe wird ein UNIX-Timestamp erwartet. Hat man diesen eingegeben, muss man die Eingabe mit einem `f` beenden. Man schreibt also beispielsweise folgendes:

`1476806931f`

WICHTIG: Während der Eigabe werden die Zeichen, die man bereits eingegeben hat, nicht angezeigt. Die Eingabe ist also blind.

Hat man die Eingabe erfolgreich getätigt, meldet sich der Teensz mit

`RTC successfully updated`

# IGC-Datei mit Logger-Datei zusammenführen
Um nun auch GPS-Daten mit in die Logger-Datei aufzunehmen, muss man diese aus einer IGC-Datei holen. Um das zu tun, benötigt man das Python-Script `merge_files.py`. Es ist ein Konsolenscript und erwartet beim Aufruf folgende Argumente:

1. Logger-Datei
2. IGC-Datei
3. Datum
4. Name der neuen Logger-Datei

Ein Aufruf könnte also folgendermaßen aussehen:
```
merge_files.py loggerfile.txt igcfile.igc 2016-09-11_05:13:46 > newloggerfile.txt
```
Erklärung der Argumente:

1. Die Logger-Datei ist die Datei, die vom Teensy erstellt wurde
2. Die IGC-Datei ist eine IGC-Datei nach dem IGC-Dateiformat
3. Der genau Zeitpunkt, zu dem der Teensy mit dem Logging begonnen hat. Der Zeitstempel hat das Format `YYYY-MM-DD_HH:MM:SS`. Dieser Zeitstempel muss GPS-Zeit sein. Also 17 Sekunden vor UTC.
4. In diese Datei wird die neue Logger-Datei geschrieben, die nun auch GPS-Daten enthält.

Führt man dieses Script nun aus, wird der eingegebene Zeitstempel als der neue Zeitpunkt des ersten Eintrags in der ursprünglichen Logger-Datei genommen. Für jeden weiteren Eintrag wird nun einfach eine Sekunde drauf gerechnet. Die vom Teensy geloggten Zeitpunkte werden also komplett ignoriert. Dannach wird die Datei wieder von vorne durchgegangen und für jeden Eintrag der Logger-Datei mit den neuen Zeitstemepeln der passende Eintrag aus der IGC-Datei gesucht, die GPS-Daten extrahiert, und der Eintrag zusammen mit den GPS-Daten in die neue Datei geschrieben.