Hardware: Raspberry Pi, SD-Card, HMUSB-Stick
Software Installation:
- Minimal Raspbian Image
- NodeJs v0.10.29
- Hamachi  (hamachi-script installieren)
- HMUSB Installation: http://www.fhemwiki.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter
  Wichtig: Take the option "Start über FHEM Skript"!  http://www.fhemwiki.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter#Start_.C3.BCber_Fhem_Startskript
- FHEM Installation
- FHEM-HMLAN Konfig: http://www.fhemwiki.de/wiki/HM-CFG-LAN_LAN_Konfigurations-Adapter#Einbindung_in_FHEM
- Cirql-Gateway über GitHub laden
- NodeJs "forever" global installieren und starten  (sudo npm -g install forever)
- Logrotation aktivieren
- Loggly Script für forever logfile ausführen, damit der sysdaemon erstellt wird: https://www.loggly.com/docs/configure-syslog-script/
- Gegebenfalls "crontab" anpassen!