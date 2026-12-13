WordPress-Entwicklungsumgebung mit Docker Compose

1\. Projektbeschreibung

Im Rahmen dieses Projekts wurde eine lokale Entwicklungs- und Integrationsumgebung für WordPress erstellt.



Ziel ist es, Entwicklungsarbeiten und Konfigurationsänderungen an einer vom Produktivsystem getrennten WordPress-Installation durchzuführen.



Dadurch sollen Ausfälle des produktiven WordPress-Intranets vermieden werden.



Das Projekt wurde als Einzelarbeit durchgeführt.



2\. Verwendete Technologien

Windows 11

Docker Desktop

Docker Compose

WordPress 6.8.3

MariaDB 11.4

phpMyAdmin 5.2.3

Git und GitHub

Git Bash

3\. Container-Architektur

Die Entwicklungsumgebung besteht aus drei Docker-Containern:



WordPress

Stellt die WordPress-Anwendung bereit.

Verbindet sich mit der MariaDB-Datenbank.

Verwendet einen Bind-Mount für wp-content.

MariaDB

Speichert die WordPress-Datenbank.

Verwendet ein Docker Named Volume.

Überprüft die Datenbankbereitschaft über einen Healthcheck.

phpMyAdmin

Ermöglicht die Verwaltung der MariaDB-Datenbank.

Ist über den Webbrowser erreichbar.

Alle Container kommunizieren über das automatisch erstellte Docker-Compose-Netzwerk.



4\. Projektstruktur

wp-int-LZ/ ├── docker-compose.yml ├── .env.example ├── .gitignore ├── README.md ├── KI\_PROMPTS.md ├── wordpress/ │ └── wp-content/ │ ├── plugins/ │ ├── themes/ │ └── uploads/ └── screenshots/



5\. Voraussetzungen

Folgende Programme werden benötigt:



Docker Desktop

Docker Compose

Git

Docker Desktop muss gestartet sein und Linux-Container verwenden.



6\. Installation

Repository klonen

git clone <REPOSITORY-URL>

Anschließend in das Projektverzeichnis wechseln:



cd wp-int-LZ

Umgebungsvariablen konfigurieren

Die Beispieldatei kopieren:



cp .env.example .env

In der Datei .env müssen individuelle Datenbankpasswörter hinterlegt werden.



Die Datei .env wird nicht in Git versioniert.



Container starten

docker compose up -d

Containerstatus überprüfen

docker compose ps

Die drei Container sollten gestartet sein. MariaDB muss den Status "healthy" anzeigen.



7\. Zugriff auf die Anwendungen

Standardmäßig sind folgende Adressen vorgesehen:



WordPress: http://localhost:8080



phpMyAdmin: http://localhost:8081



Da auf dem Entwicklungsrechner bereits Pi-hole Port 8080 verwendet, wurde WordPress lokal auf Port 8082 konfiguriert.



Die Portänderung erfolgt über die lokale .env-Datei:



WORDPRESS\_PORT=8082



Die Datenbank ist ausschließlich innerhalb des Docker-Netzwerks erreichbar.



8\. Persistente Datenspeicherung

MariaDB

Die Datenbank verwendet ein Named Volume:



db\_data



Dadurch bleiben die Datenbankdaten beim Entfernen und Neuerstellen der Container erhalten.



WordPress

Das Verzeichnis wordpress/wp-content wird über einen Bind-Mount mit dem Container verbunden.



Dadurch können Plugins, Themes und andere Inhalte lokal bearbeitet werden.



9\. Funktionstests

Folgende Tests wurden durchgeführt:



Test	Ergebnis

Docker Compose starten	Erfolgreich

MariaDB Healthcheck	Healthy

WordPress aufrufen	Erfolgreich

phpMyAdmin aufrufen	Erfolgreich

WordPress-Anmeldung	Erfolgreich

phpMyAdmin-Anmeldung	Erfolgreich

Container entfernen und neu erstellen	Erfolgreich

Daten nach Neustart weiterhin vorhanden	Erfolgreich

Der Persistenztest wurde mit folgenden Befehlen durchgeführt:



docker compose down

docker compose up -d

Anschließend waren die bestehenden Benutzerkonten und Daten weiterhin vorhanden.



10\. Screenshots

WordPress-Dashboard
WordPress-Dashboard

phpMyAdmin
phpMyAdmin



11\. Sicherheit

Folgende Sicherheitsmaßnahmen wurden umgesetzt:



Zugangsdaten werden in einer lokalen .env-Datei gespeichert.

Die .env-Datei wird durch .gitignore ausgeschlossen.

Die Datenbank ist nicht direkt vom Host erreichbar.

WordPress und phpMyAdmin sind an 127.0.0.1 gebunden.

Für die Docker-Images werden definierte Versionen verwendet.

Die Umgebung ist ausschließlich für lokale Entwicklungszwecke vorgesehen.

12\. Git-Workflow

Die Entwicklung erfolgt auf dem Branch:



feature/docker-setup



Nach Fertigstellung wird ein Pull-Request gegen main erstellt.



Da das Projekt als Einzelarbeit durchgeführt wird, erfolgt die Codeprüfung eigenständig.



13\. KI-Unterstützung

Bei der Erstellung der Docker-Umgebung wurde Microsoft Copilot unterstützend eingesetzt.



Die wichtigsten Prompts und Ergebnisse sind in KI\_PROMPTS.md dokumentiert.


14\. Projektabschluss und Qualitätssicherung
Das Projekt wurde eigenständig als Einzelarbeit umgesetzt.

Vor der Freigabe wurden folgende Prüfungen durchgeführt:

Docker-Compose-Konfiguration auf Gültigkeit geprüft
Erfolgreicher Start aller drei Container
MariaDB-Healthcheck erfolgreich
WordPress-Installation und Anmeldung getestet
phpMyAdmin-Anmeldung getestet
Datenpersistenz durch Neuerstellung der Container überprüft
Schutz der lokalen Zugangsdaten durch .gitignore kontrolliert
Die Änderungen wurden auf dem Feature-Branch feature/docker-setup entwickelt.

Die Übernahme in den main-Branch erfolgt über einen Pull-Request mit eigenständiger Prüfung.

15\. Branch-Schutz und Einzelarbeit
Für den Branch main wurde auf GitHub ein Ruleset mit dem Namen main-branch-protection erstellt.

Folgende Schutzmaßnahmen wurden konfiguriert:

Pull-Request vor dem Merge erforderlich
Mindestens eine Review-Freigabe vorgesehen
Löschen des main-Branches eingeschränkt
Force-Pushes blockiert
Das Ruleset wurde auf Active gesetzt.

Da das Repository privat ist und der verwendete GitHub-Tarif die Durchsetzung der Rulesets nicht unterstützt, werden die Regeln derzeit nicht technisch erzwungen.

Das Projekt wurde als Einzelarbeit durchgeführt. Daher konnte kein unabhängiger Review durch ein weiteres Teammitglied erfolgen.

Stattdessen wurden die Änderungen eigenständig geprüft und die Funktionstests dokumentiert.

Teil 2: Erweiterung um Wiki.js und Grafana
16. Projektbeschreibung
Die bestehende WordPress-Docker-Umgebung wurde um zwei zusätzliche Anwendungen erweitert:

Wiki.js als interne Wissensdatenbank
Grafana als Monitoring- und Visualisierungsplattform
Ziel ist es, zusätzliche interne IT-Werkzeuge parallel zur bestehenden WordPress-Entwicklungsumgebung bereitzustellen.

Das Projekt wurde weiterhin als Einzelarbeit durchgeführt.

17. Erweiterte Docker-Architektur
Die Umgebung besteht nun aus fünf Docker-Services:

Service	Docker-Image	Host-Port
WordPress	wordpress:6.8.3-php8.3-apache	8082
MariaDB	mariadb:11.4	Intern
phpMyAdmin	phpmyadmin:5.2.3	8081
Wiki.js	ghcr.io/requarks/wiki:2	8083
Grafana	grafana/grafana:10.4.19	8084
Alle Container verwenden das gemeinsame Docker-Compose-Netzwerk.

Wiki.js verwendet eine eigene Datenbank namens wikidb innerhalb des bestehenden MariaDB-Containers.

Grafana verwendet eine interne SQLite-Datenbank.

18. Konfiguration
Wiki.js
Für Wiki.js wurde ein separater Datenbankbenutzer erstellt.

Datenbank: wikidb Benutzer: wikiuser

Der Benutzer besitzt ausschließlich Berechtigungen für die Datenbank wikidb.

Das Datenbankpasswort wird über die lokale .env-Datei bereitgestellt und nicht in Git versioniert.

Grafana
Grafana verwendet ein eigenes Named Volume:

grafana_data

Dadurch bleiben Einstellungen, Benutzerkonten und Dashboards beim Neuerstellen des Containers erhalten.

19. Starten der Umgebung
Alle fünf Container werden mit folgendem Befehl gestartet:

docker compose up -d
Der Status kann überprüft werden mit:

docker compose ps
Die MariaDB muss den Status healthy erreichen.

20. Zugriff auf die Anwendungen
Anwendung	URL
WordPress	http://localhost:8082
phpMyAdmin	http://localhost:8081
Wiki.js	http://localhost:8083
Grafana	http://localhost:8084
Die Webanwendungen sind ausschließlich über localhost erreichbar.

21. Funktionstests
Folgende Tests wurden durchgeführt:

Test	Ergebnis
Alle fünf Container starten	Erfolgreich
MariaDB-Healthcheck	Healthy
WordPress erreichbar	Erfolgreich
phpMyAdmin-Anmeldung	Erfolgreich
Wiki.js-Installation	Erfolgreich
Wiki.js-Anmeldung	Erfolgreich
Grafana-Anmeldung	Erfolgreich
Container nach PC-Neustart gestartet	Erfolgreich
Wiki.js-Logs überprüft	Keine erkennbaren kritischen Fehler
Grafana-Logs überprüft	Keine erkennbaren kritischen Fehler
Die Log-Prüfung erfolgte mit:

docker compose logs --tail=30 wiki
docker compose logs --tail=30 grafana
22. Screenshots
Wiki.js
Wiki.js

Grafana
Grafana

23. Aufgetretene Probleme
Grafana-Image konnte nicht heruntergeladen werden
Problem:

Das ursprünglich vorgegebene Docker-Image grafana/grafana:10 konnte nicht heruntergeladen werden.

Docker meldete:

docker.io/grafana/grafana:10: not found

Lösung:

Der Image-Tag wurde auf eine konkrete Version geändert:

grafana/grafana:10.4.19

Anschließend konnte das Image erfolgreich heruntergeladen und der Container gestartet werden.

Portkonflikte
Da Port 8080 bereits durch einen bestehenden Pi-hole-Container belegt war, wurde WordPress weiterhin über Port 8082 betrieben.

Für die neuen Anwendungen wurden folgende Ports verwendet:

Wiki.js: 8083
Grafana: 8084
Dadurch konnten alle vier Webanwendungen gleichzeitig betrieben werden.

24. Ergebnis
Die bestehende WordPress-Docker-Umgebung wurde erfolgreich um Wiki.js und Grafana erweitert.

Alle fünf Docker-Container laufen gleichzeitig.

Die vier Webanwendungen sind über ihre jeweiligen localhost-Adressen erreichbar.

Die bestehenden WordPress-Daten blieben erhalten.

Die Erweiterung wurde auf dem Feature-Branch feature/wiki-grafana durchgeführt.