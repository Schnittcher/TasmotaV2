# Changelog

## 18.12.2026 - Version 1.0.7

### Fixes
- Sensorwert „Battery“ wird in Prozent ohne Nachkommastellen angezeigt, „Voltage“ von Sensoren mit drei statt einer Nachkommastelle.

## 18.12.2026 - Version 1.0.6

### Fixes
- Spezialhardware (zum Beispiel Port-Erweiterungen PCF8574 und MCP230xx, PWM-Treiber PCA9685, Radar LD2410) wird jetzt auch in der Antwort auf die Statusabfrage erkannt. Bisher konnten dabei zusätzliche Sensorvariablen (zum Beispiel „PCF8574-1 D0“) entstehen, die sich danach nicht mehr aktualisierten. Diese alten Variablen können gelöscht werden.

## 15.12.2026 - Version 1.0.5

### Neu
- iBeacons: Neue Variable „zuletzt gesehen“ (Zeitpunkt der letzten Meldung). Sie ersetzt „Meldungen pro Sekunde“, die fast immer 0 war. Die alten Variablen `iBeacon_<MAC>_PerSec` werden nicht mehr aktualisiert und können gelöscht werden.
- iBeacons: Die Instanz bietet „iBeacon abwesend nach (Minuten)“ an. Meldet ein Beacon so lange nichts, wird er auf abwesend gesetzt. Die Einstellung erscheint erst, wenn das Gerät iBeacons gemeldet hat.
- iBeacons: „Neue iBeacons anlegen“ lässt sich ausschalten, damit keine fremden Beacons mehr Variablen anlegen (erscheint ebenfalls erst, wenn das Gerät iBeacons gemeldet hat).
- „Zusätzliche Funktionen“ sind jetzt ein aufklappbares Feld mit einer Checkbox je Funktion statt eines Textfelds. Eine bisherige Eingabe wird beim Update übernommen. Funktionen, die die Instanz selbst gefunden hat, sind eingeschaltet und lassen sich nicht abwählen.
- Die Einstellungen für iBeacons stehen in einem aufklappbaren Feld „iBeacons“.

### Fixes
- „Sensorvariablen automatisch anlegen“ (jetzt „Neue Sensorvariablen automatisch anlegen“) schaltet nur noch das Anlegen neuer Variablen ab. Vorhandene Sensorvariablen werden weiter aktualisiert, bisher blieben sie stehen.

## 14.12.2026 - Version 1.0.4

### Fixes
- iBeacons bekommen je MAC-Adresse eigene Variablen (Status, RSSI, Meldungen pro Sekunde). Bisher überschrieben sich alle Beacons gegenseitig. Die alten Variablen `IBEACON ...` werden nicht mehr aktualisiert und können gelöscht werden.

## 13.12.2026 - Version 1.0.3

### Neu
- Eigene Schalter: In der Geräteinstanz lassen sich Schalter für eigene Tasmota-Befehle anlegen, zum Beispiel für einen GPIO, den ein Berry-Skript schaltet. Die Variable ist steuerbar und folgt den Rückmeldungen des Geräts. Ein Beispielskript steht in der Dokumentation.

## 13.12.2026 - Version 1.0.2

### Fixes
- Geräte mit Ethernet zeigen Hostname und IP-Adresse der Ethernet-Verbindung. Bisher blieben die Variablen leer.
- Der Konfigurator zeigt bei Geräten ohne WLAN-Verbindung keine IP-Adresse 0.0.0.0 mehr.

## 25.10.2026 - Version 1.0.1

### Neu
- Das Anwesenheitsradar HLK-LD2410 wird erkannt und bekommt Entfernungen, Energien, Haltezeit und Empfindlichkeit als Variablen. Die Werte für Haltezeit und Empfindlichkeit sind steuerbar, ungültige Eingaben werden nicht gesendet. Es ist noch nicht an einem echten Gerät geprüft.

### Fixes
- Variablen aus Listen von Sensorwerten tragen jetzt eine Nummer in der Beschriftung (zum Beispiel "Distance 1" bis "Distance 3") und heißen nicht mehr alle gleich.
- Der Dokumentationslink der Instanzen führt jetzt zur Dokumentation auf deinsmarthome.info.

## 16.10.2026 - Version 1.0 (Beta Version)

### Neu
- Erste Fassung: Relais, Licht, Rollläden, Taster, Schalter, Sensoren, Energie und Erreichbarkeit, gesteuert durch die Discovery des Geräts.
- Sensoren und Energiewerte entstehen automatisch aus der Telemetrie, auch für Sensoren ohne eigene Unterstützung.
- Spezialhardware wird an der GPIO-Belegung erkannt und bekommt ihre Variablen und Befehle automatisch. Im Funktionskatalog stehen der Lüfter Sonoff iFan02/iFan03 (Lüfterstufe 0 bis 3) und der Fingerabdrucksensor AS608 mit ID, Name zur ID (Liste in der Instanz), Treffergenauigkeit, Anzahl sowie Anlernen und Löschen.
- Neue Instanzen fragen beim Anlegen sofort den kompletten Zustand und die Hardware des Geräts ab, auch wenn sie über den Konfigurator angelegt werden.
- Mit der Option "Systemvariablen" zeigt die Instanz auch Modul und Group-Topic des Geräts.
- Port-Erweiterungen MCP230xx und PCF8574 sowie der PWM-Treiber PCA9685 werden an ihren Meldungen erkannt. Je Pin entsteht eine Variable, Ausgänge und PWM-Kanäle sind steuerbar.
- LED-Streifen (WS2812) werden an der GPIO-Belegung erkannt und bekommen Pixelanzahl, Überblendung, Geschwindigkeit und eine Auswahl der Lichtprogramme (Schema). Das Schema ist bei allen Lichtern eine Auswahl statt einer Zahl.
- Neue Funktion `TASV2_SendCommandWait`: sendet einen Befehl und wartet auf die Antwort des Geräts, für Skripte, die das Ergebnis sofort brauchen.
- Geräte mit IR-Empfänger bekommen automatisch Variablen für Protokoll, Bits, Daten und Hash des zuletzt empfangenen IR-Codes.
- Geräte mit Energiemessung bekommen automatisch die steuerbaren Variablen für die Leistungsgrenzen (MaxPower, MaxPowerHold, MaxPowerWindow).
- Rollläden haben eine Variable "Sperre" (ShutterLock), steuerbar.
- Neue Variable "Zustand beim Einschalten" (PowerOnState) für jedes Gerät, steuerbar mit den Werten 0 bis 5. Achtung: Wert 4 sperrt das Schalten der Relais.
- Der Konfigurator findet Geräte über MQTT, ohne einen IP-Bereich zu durchsuchen.
