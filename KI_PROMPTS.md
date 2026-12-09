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

