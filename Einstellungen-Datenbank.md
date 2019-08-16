Damit auf die Datenbank und Tabelle richtig zugegriffen werden kann, ist ein lokaler Server von Tozzi nötig:
[https://github.com/DottoreTozzi/iSpindel-TCP-Server](https://github.com/DottoreTozzi/iSpindel-TCP-Server)
Richtet den Server nach der Dokumentation ein.
Darüber hinaus ist es wichtig, parallel zu dem root-Account einen zweiten Nutzer zu erstellen, welcher lediglich Zugriff auf die iSpindle-Datenbank hat. Dieser bekommt erweiterte Rechte damit über den KBH auf die Datenbank zugegriffen werden kann.

Meldet euch mit dem root-Nutzer per phpmyadmin an der Datenbank an und öffnete den Tab "Benutzer":
![phpmyadmin Benutzer](https://i.ibb.co/qnxHX5J/phpmyadmin-Startpage-Benutzer.png)

Klickt in dem nächsten Fenster auf "Rechte ändern" des neuen Nutzers (hier iSpindle):
![Rechte ändern](https://i.ibb.co/6nmQMgh/phpmyadmin-Benutzer-bersicht.png)

Ändert die Einstellungen wie auf dem Bild 
![Globale Rechte](https://i.ibb.co/yNWXcbf/phpmyadmin-Global.png)

und klickt euch oben mit "Anmelde-Informationen" ins nächste Menu:
![Anmelde-Informationen](https://i.ibb.co/VwtyL5g/phpmyadmin-Host.png)

In diesem Menu müsste ihr unter dem Menu "Host" das Feld auf "Jeder Host" ändern. Ob ihr den alten Account beibehaltet oder  löscht, ist egal.
Bestätigt zum Schluss alle Eingaben mit "OK" und die Verbindung zu der Datenbank sollte funktionieren. Testet dies im KBH mit "Teste die Verbindung".