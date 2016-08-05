# WLAN-Automat WPA2 Umstellung

Ich habe alles ein wenig Modifiziert und somit auf WPA2 umgestellt. Dazu sind nur wenige änderungen nötigt.

Zuerst wechseln wir wieder auf

`sudo -i`

Dann öffnen wir die wlankeygen Datei im Verzeichniss /usr/local/bin

`vim /usr/local/bin/wlankeygen`

Dort ändern wir folgende Paramter

`qrencode -t PNG -o /var/guestwlan/android.png -s 4 "WIFI:T:WPA;S:anaxima;P:${WLANPSK};H:false;"`
`qrencode -t PNG -o /var/guestwlan/windows.png -s 4 "WIFI;T:WPA;S:anaxima;P:${WLANPSK};H:false;"`

zu

`qrencode -t PNG -o /var/guestwlan/android.png -s 4 "WIFI:T:WPA2;S:anaxima;P:${WLANPSK};H:false;"`
`qrencode -t PNG -o /var/guestwlan/windows.png -s 4 "WIFI;T:WPA2;S:anaxima;P:${WLANPSK};H:false;"`

Dann müssen wir noch die hostapd.conf anpassen

`vim /etc/hostapd/hostapd.conf`

und folgenden Eintrag ändern

`wpa=1 # This sets the security settings to WPA`
`#wpa=2 # This sets the security settings to WPA2`

zu
`#wpa=1 # This sets the security settings to WPA`
`wpa=2 # This sets the security settings to WPA2`

dann einfach das Gerät rebooten

`reboot now`

Und schon haben wir neue QR-Codes und ein WPA2 gesichertes WIFI