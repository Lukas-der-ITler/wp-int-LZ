Dokumentation der KI-Unterstützung

1\. Allgemeine Informationen

Projekt: WordPress-Entwicklungsumgebung mit Docker Compose



Durchführung: Einzelarbeit



KI-Werkzeug: Microsoft Copilot



Ziel der KI-Unterstützung: Unterstützung bei der Planung, Konfiguration, Fehleranalyse und Dokumentation einer lokalen WordPress-Entwicklungsumgebung.



2\. Planung der Docker-Umgebung

Prompt

Welche Docker-Container werden benötigt, um eine lokale WordPress-Entwicklungsumgebung mit MariaDB und phpMyAdmin bereitzustellen?



Ergebnis

Die KI unterstützte bei der Planung einer Umgebung mit drei Services:



WordPress

MariaDB

phpMyAdmin

Die Kommunikation erfolgt über das automatisch erstellte Docker-Compose-Netzwerk.



3\. Auswahl der Docker-Images

Prompt

Welche Docker-Images und Versionen eignen sich für eine reproduzierbare WordPress-Entwicklungsumgebung?



Ergebnis

Folgende Images wurden ausgewählt:



wordpress:6.8.3-php8.3-apache

mariadb:11.4

phpmyadmin:5.2.3

Es wurden feste Versionstags statt latest verwendet, um unkontrollierte Versionswechsel zu vermeiden.



4\. MariaDB-Healthcheck

Prompt

Wie kann sichergestellt werden, dass WordPress erst startet, wenn MariaDB betriebsbereit ist?



Ergebnis

Die KI empfahl einen Healthcheck für MariaDB:



healthcheck:

&#x20; test: \["CMD", "healthcheck.sh", "--connect", "--innodb\_initialized"]

&#x20; interval: 10s

&#x20; timeout: 5s

&#x20; retries: 10

&#x20; start\_period: 30s

WordPress verwendet zusätzlich:



depends\_on:

&#x20; db:

&#x20;   condition: service\_healthy

Dadurch wartet WordPress auf die erfolgreiche Bereitschaftsprüfung der Datenbank.



5\. Persistente Datenspeicherung

Prompt

Wie können Datenbankdaten dauerhaft gespeichert und WordPress-Dateien lokal bearbeitet werden?



Ergebnis

Für MariaDB wurde ein Named Volume eingerichtet.



Für WordPress wurde ein Bind-Mount verwendet:



volumes:

&#x20; - ./wordpress/wp-content:/var/www/html/wp-content

Damit können WordPress-Dateien lokal bearbeitet werden.



6\. Sicherheit und Umgebungsvariablen

Prompt

Wie lassen sich Datenbankpasswörter sicher in einer Docker-Compose-Umgebung verwalten?



Ergebnis

Die KI empfahl:



Verwendung einer lokalen .env-Datei

Bereitstellung einer .env.example

Ausschluss der .env über .gitignore

Keine Passwörter im GitHub-Repository

Die Konfiguration wurde mit folgendem Befehl überprüft:



git check-ignore -v .env

Die Prüfung war erfolgreich.



7\. Portkonflikt mit Pi-hole

Problem

Port 8080 war bereits durch einen bestehenden Pi-hole-Container belegt.



Prompt

Wie kann WordPress betrieben werden, ohne den bestehenden Pi-hole-Container zu verändern?



Ergebnis

Die KI empfahl eine konfigurierbare Portzuordnung.



Standardport: 8080



Lokaler Entwicklungsport: 8082



Die Anpassung erfolgt über die lokale .env-Datei.



Dadurch bleiben die bestehenden Docker-Container unverändert.



8\. Inbetriebnahme und Funktionstests

Prompt

Wie können die Docker-Container gestartet und auf ihre Funktionsfähigkeit überprüft werden?



Ergebnis

Folgende Befehle wurden verwendet:



docker compose config --quiet

docker compose up -d

docker compose ps

Die Konfiguration wurde erfolgreich geprüft.



Alle drei Container konnten gestartet werden.



MariaDB erreichte den Status healthy.



WordPress und phpMyAdmin waren über den Webbrowser erreichbar.



9\. Persistenztest

Prompt

Wie kann überprüft werden, ob die Datenbankdaten nach dem Entfernen der Container erhalten bleiben?



Ergebnis

Die KI empfahl folgende Befehle:



docker compose down

docker compose up -d

Anschließend wurden die Anwendungen erneut aufgerufen.



Die bestehenden Benutzerkonten und Anmeldedaten waren weiterhin gültig.



Damit wurde die Datenpersistenz erfolgreich getestet.



10\. Bewertung der KI-Unterstützung

Microsoft Copilot wurde zur technischen Unterstützung während des Projekts eingesetzt.



Besonders hilfreich war die KI bei:



Erstellung der Docker-Compose-Konfiguration

Erklärung der Container-Abhängigkeiten

Einrichtung des Datenbank-Healthchecks

Unterscheidung zwischen Named Volumes und Bind-Mounts

Analyse und Lösung des Portkonflikts

Durchführung der Funktionstests

Erstellung der Projektdokumentation

Die vorgeschlagenen Konfigurationen wurden eigenständig umgesetzt und praktisch getestet.



Die Verantwortung für die technische Umsetzung und Überprüfung lag beim Projektbearbeiter.





Teil 2: Erweiterung um Wiki.js und Grafana

11\. Planung der Erweiterung

Prompt (sinngemäß)

Wie kann die bestehende WordPress-Docker-Umgebung um Wiki.js und Grafana erweitert werden?



Ergebnis

Die KI unterstützte bei der Erweiterung der bestehenden docker-compose.yml um zwei zusätzliche Services.



Die bisherigen Container blieben erhalten.



Wiki.js und Grafana wurden in das bestehende Docker-Compose-Netzwerk integriert.



12\. Portkonfiguration

Prompt (sinngemäß)

Wie können Wiki.js und Grafana gleichzeitig betrieben werden, obwohl beide intern Port 3000 verwenden?



Ergebnis

Die KI empfahl unterschiedliche Host-Ports:



Wiki.js: 8083

Grafana: 8084

Beide Anwendungen verwenden innerhalb ihrer Container weiterhin Port 3000.



Die Portfreigaben wurden auf 127.0.0.1 beschränkt.



13\. Datenbankanbindung von Wiki.js

Prompt (sinngemäß)

Kann Wiki.js mit der bestehenden MariaDB verbunden werden, ohne die WordPress-Datenbank zu verändern?



Ergebnis

Die KI unterstützte bei der Einrichtung einer separaten Datenbank innerhalb des vorhandenen MariaDB-Containers.



Datenbank: wikidb Benutzer: wikiuser



Der Benutzer erhielt ausschließlich Berechtigungen für die Datenbank wikidb.



Die Zugangsdaten wurden in der lokalen .env gespeichert.



14\. Persistenz von Grafana

Prompt (sinngemäß)

Wie können Grafana-Einstellungen und Dashboards dauerhaft gespeichert werden?



Ergebnis

Die KI empfahl ein Docker Named Volume:



grafana\_data



Dieses wird in den Container eingebunden:



volumes:

&#x20; - grafana\_data:/var/lib/grafana

Damit bleiben Grafana-Daten beim Neuerstellen des Containers erhalten.



15\. Fehleranalyse beim Grafana-Image

Problem

Das vorgegebene Image grafana/grafana:10 konnte nicht heruntergeladen werden.



Prompt (sinngemäß)

Warum kann Docker das Grafana-Image mit dem Tag 10 nicht herunterladen?



Ergebnis

Die KI identifizierte den nicht verfügbaren Image-Tag als Ursache.



Als Lösung wurde die konkrete Version grafana/grafana:10.4.19 verwendet.



Der anschließende Download war erfolgreich.



16\. Funktionstests

Prompt (sinngemäß)

Wie kann überprüft werden, ob alle fünf Docker-Container ordnungsgemäß funktionieren?



Ergebnis

Folgende Befehle wurden verwendet:



docker compose config --quiet

docker compose config --services

docker compose up -d

docker compose ps

Alle fünf Services konnten erfolgreich gestartet werden.



Die vier Webanwendungen waren gleichzeitig erreichbar.



Die Anmeldung bei Wiki.js und Grafana funktionierte.



17\. Log-Analyse

Prompt (sinngemäß)

Wie können die Logs von Wiki.js und Grafana auf Fehler überprüft werden?



Ergebnis

Die KI empfahl folgende Befehle:



docker compose logs --tail=30 wiki

docker compose logs --tail=30 grafana

Die Logs wurden überprüft.



Wiki.js meldete einen laufenden HTTP-Server und einen erfolgreich initialisierten MariaDB-Treiber.



Grafana meldete einen laufenden HTTP-Server und erfolgreich abgeschlossene Datenbankmigrationen.



In den geprüften Logauszügen wurden keine kritischen Fehler festgestellt.



18\. Bewertung der KI-Unterstützung

Die KI unterstützte insbesondere bei:



Erweiterung der Docker-Compose-Konfiguration

Auswahl der Host-Ports

Einrichtung der Wiki.js-Datenbank

Konfiguration der Datenbankberechtigungen

Einrichtung des Grafana-Volumes

Fehleranalyse beim Grafana-Image

Durchführung der Funktionstests

Auswertung der Container-Logs

Alle vorgeschlagenen Änderungen wurden eigenständig umgesetzt und praktisch überprüft.



Die Verantwortung für die Umsetzung lag beim Projektbearbeiter.

