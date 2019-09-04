Ich empfehle das vorgefertigte Image von Tozzi:
https://hobbybrauer.de/forum/viewtopic.php?f=58&t=15915

Damit funktioniert schon fast alles:
Es muss die Datenbank noch für das gesamte Netzwerk frei gegeben werden.
1. Verbindet euch per ssh mit dem Pi
2. gebt ein: sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
3. Sucht die Stelle mit "bind-address"
4. Tragt dort anstatt 127.0.0.1 = 0.0.0.0 ein
5. ctrl + x
6. mit "j" bestätigen
7. sudo systemctl restart mariadb -> startet den service neu
8. Spaß haben :)

siehe hierzu auch:
https://websiteforstudents.com/configure-remote-access-mysql-mariadb-databases/
