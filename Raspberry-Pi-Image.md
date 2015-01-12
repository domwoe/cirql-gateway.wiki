Hardware: Raspberry Pi, SD-Card, HMUSB-Stick
Software Installation:
- Raspbian Image
- Extend Partition to max Size mit raspi-config
- Set Timezone mit raspi-config
- NodeJs v0.10.33

`git clone https://github.com/joyent/node.git`

`cd node`

`git checkout v0.10.33 #Try checking nodejs.org for what the stable version is`

`./configure && make && sudo make install`

- Hamachi  (hamachi-script installieren)

wget https://secure.logmein.com/labs/logmein-hamachi_2.1.0.130-1_armhf.deb

sudo dpkg -i logmein-hamachi_2.1.0.119-1_armhf.deb

- FHEM Installation

http://www.fhemwiki.de/wiki/Raspberry_Pi

- HMUSB Installation: http://www.fhemwiki.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter
  Wichtig: Take the option "Start über FHEM Skript"!  http://www.fhemwiki.de/wiki/HM-CFG-USB_USB_Konfigurations-Adapter#Start_.C3.BCber_Fhem_Startskript

- FHEM-HMLAN Konfig: http://www.fhemwiki.de/wiki/HM-CFG-LAN_LAN_Konfigurations-Adapter#Einbindung_in_FHEM

`define hmusb HMLAN 127.0.0.1:1234`

`attr hmusb hmId FAC111`

`attr hmusb hmLanQlen 1_min`

`attr hmusb wdTimer 25`

- Cirql-Gateway über GitHub laden
- NodeJs "forever" global installieren und starten  (sudo npm -g install forever)
  .foreverignore anlegen für .git folder

- Logrotation aktivieren
- Loggly Script für forever logfile ausführen, damit der sysdaemon erstellt wird: https://www.loggly.com/docs/configure-syslog-script/

Start der NodeJS app mit:
forever start -w --watchDirectory . --spinSleepTime 5000 -l ~/cirql.log --append app.js

Crontabs anpassen

`SHELL=/bin/sh`

`PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin`

`@reboot 	 cd /home/pi/cirql-gateway/ && /usr/local/bin/forever start -c /usr/local/bin/node -w --watchDirectory . --spinSleepTime 5000 -l /home/pi/cirql.log --append /home/pi/cirql-gateway/app.js`

`CheckHamachi Script draufmachen und dann crontab`

`SHELL=/bin/sh`

`PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin`

`*/9        *          *             *                *          ~/checkhamachi.sh >> ~/checkhamachiCron.log 2>&1`