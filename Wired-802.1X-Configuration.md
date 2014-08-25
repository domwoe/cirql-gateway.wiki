### /etc/wpa_supplicant.wired.conf
-------------------------------------
`ctrl_interface=/var/run/wpa_supplicant`
`ctrl_interface_group=root`
`network={`
  `key_mgmt=IEEE8021X`
  `eap=MD5`
  `identity="user"`
  `password="password"`
`}`

***
### /etc/network/interfaces
-------------------------------------
auto lo

iface lo inet loopback
**iface eth0 inet dhcp**
**wpa-driver wired**
**wpa-conf /etc/wpa_supplicant.wired.conf**

allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet dhcp
