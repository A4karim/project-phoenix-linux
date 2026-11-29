# Project Phoenix — Linux-Wiederbelebung (Deutsch)

Entwurf v0.1. Unsere Beobachtungen beziehen sich auf das dokumentierte MacBook Air, nicht auf jedes Gerät.

## 1. Vorbereitung
Datensicherung erstellen und überprüfen. Modell, RAM, CPU und Betriebssystemversion erfassen. 64-Bit-Kompatibilität sowie WLAN, Grafik und Speicher prüfen. Unterstütztes Linux Mint XFCE von https://linuxmint.com/download.php beziehen. Offizielle Installationsanleitung: https://linuxmint-installation-guide.readthedocs.io/. ISO prüfen und zunächst einen Live-USB testen. Das Löschen eines Datenträgers vernichtet dessen Daten.

## 2. Ausgangswerte erfassen
```sh
free -h
systemd-analyze
systemd-analyze critical-chain
```
Startzeiten unter vergleichbaren Bedingungen messen. AppArmor und andere Sicherheitsdienste nicht zur Beschleunigung deaktivieren.

## 3. Optionale RAM-Optimierung
Vorhandene ZRAM-Konfiguration und Paketverfügbarkeit prüfen:
```sh
zramctl
apt policy zram-tools
```
Falls keine konkurrierende ZRAM-Konfiguration besteht und das Paket verfügbar ist:
```sh
sudo apt install zram-tools
zramctl
```
Nach Neustart erneut prüfen. Rückgängig: neu installiertes Paket mit sudo apt remove zram-tools entfernen und neu starten. Bestehenden Swap nicht blind deaktivieren.

## 4. Desktop gestalten
Plank installieren, sofern verfügbar:
```sh
sudo apt install plank
```
Über das Anwendungsmenü starten. XFCE-Leiste optional nach oben verschieben. Plank unter Sitzung und Startverhalten > Automatisch gestartete Anwendungen hinzufügen. Zum Rückgängigmachen den Autostarteintrag entfernen. Doppelte Docks vermeiden.

## 5. Browser und Autostart
Optionale Autostartprogramme einzeln prüfen. Updates, Netzwerk, Barrierefreiheit und Sicherheitskomponenten beibehalten. Firefox-Hardwarebeschleunigung unter Einstellungen > Leistung vergleichend testen und bei Verschlechterung ursprüngliche Einstellung wiederherstellen.

## 6. SSD-Wartung
```sh
systemctl is-enabled fstrim.timer
```
Bei unterstützter SSD und deaktiviertem Timer kann sudo systemctl enable --now fstrim.timer sinnvoll sein. Ursprünglichen Zustand dokumentieren. Auch bei unauffälligen SMART-Werten Backups behalten.

## 7. Funktionstest
WLAN, Ton, Energiesparmodus, Tastatur, Grafik, Browser und benötigte Anwendungen testen. Für Citrix eine unterstützte Version vom Hersteller verwenden und Arbeitgeber-IT-Vorgaben beachten. Keine Patientendaten oder Zugangsdaten veröffentlichen.

Siehe [ersten Erfahrungsbericht](../case-studies/macbook-air.md). Exaktes Gerätemodell und Distributionsversion sind noch zu bestätigen. Kein automatisches Installationsskript enthalten.
