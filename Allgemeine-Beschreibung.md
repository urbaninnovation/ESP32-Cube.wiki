 
Es geht um die Vernetzung von Mikrocontroller (auch µController, µC, MCU). Dies soll ein IOT Basis/ Grundarchitektur soll Grundlage für diverse Anwendungen sein. 
 
Die Grundidee ist, dass die Cubes Sensoren und Aktoren haben, die sie dem Netz zur Verfügung stellen.
 
Die Cubes melden sich an einen Socket Server (Siehe Sript Server) an. Nts steht für NEW TECH STACK. Der Server kennt alle Cubes und verteilt Daten.
 
Das Projekt ist in GITHUB abgelegt.
 
 
1)    Aufbau des Cubes (Lokale Komponenten).
 
Der Cube besteht aus einem ESP32, einem 4-Stelligen / Segment Display und einem Temperatursensor DHT22. (Rund 13 Euro)
 
In eine Steuerdatei sind WLAN Informationen hinterlegt. Beim Booten geht es die einzelnen bekannten Netze durch und versucht sich zu verbinden. Die erste Verbindung die geht, nimmt er und verbindet sich. Das Display zeigt die letzte Zahl der IP Verbindung an.
 
Nun kann man mit jedem Device, das mit dem Wlan connectet ist, die IP aufrufen und bekommt Zugang zu ESP32 der seinerseits als Server eine HTML Seite hostet.
 
Somit wird der Bootvorgang folgender maßen ablaufen: ESP steht als Server zur Verfügung – Ein kurzes blinken der LED. Der ESP verbindet sich erfolgreich mit dem : Siehe Skript Server . Ein kurzes Blinken des ESP32 -  keine Conection schnelles 5 maliges schnelles Blinken
 
 
Auf dieser HTML/Seite kann der ESP gesteuert werden.
-       Dispaly ein/aus
-       LED ein/aus
-       Animation ein
 
Genauso sieht man die Temperatur, die der Cube misst.
 
Über den Button TIME holt man dich die Zeit vom globalen Server  
 
2)    Aufbau der globalen Komponenten
 
Der einzelne Cube verbindet sich sofort, nachdem er ein WLAN/Internet hat, mit dem fest verdrahteten Server  (Siehe Skript Server). An diesem Server meldet er sich über die Eindeutige Socket ID (Wird nach Connection auf der WEB Seite der lokalen Cubes angezeigt) an.
 
Die Anbindung geschieht über das Web socket/ socketIO Protokoll. Besonders das WEB socket Protokoll ist sehr schnell (nur wenige Daten müssen übertragen werden.), verzichtet aber auf Komfort. So überprüft es nicht, ob die Pakete angekommen sind. 
 
Der Server kann z.b. die Anfrage“ Time“ beantworten. Auf Time antwortet er mit der Rückgabe der aktuellen Zeit.
 
Gibt man auf der Konsole des Servers den Befehl /cmd act ein (/cmd für command) blinkt die LED an allen angeschlossenen Cubes einmal.
 
Die Funktionen können beliebig erweitert werden.