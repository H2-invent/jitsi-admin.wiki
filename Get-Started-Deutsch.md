# Installation von Jitsi Admin

[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg)](code_of_conduct.md)
[![Crowdin](https://badges.crowdin.net/jitsi-admin/localized.svg)](https://crowdin.com/project/jitsi-admin)

Dieser Leitfaden beschreibt die Schritte zur Installation des Jitsi Admin mit Docker und Docker-Compose. Der einfachste Weg, Jitsi Admin zu installieren, ist die Verwendung der vorkonfigurierten Dockerimages und der mitgelieferten Konfigurationsdateien. Der Composer wird die Anwendung zusammen mit einem __Treafik Load Balancer__, __MySQL Database__ und __Keycloak__ einrichten. Bitte führen Sie die folgenden Schritte als root-Benutzer durch.
```sh
su root
cd /tmp
```

### Schritt 1: Installieren Sie Docker und Docker-Compose
Zuerst müssen Sie ein APT-Repository konfigurieren und Docker und Docker-Compose in der neuesten Version installieren.
```sh
wget https://git.h2-invent.com/Meetling/Docker-Compose/raw/branch/main/installDocker.sh
bash installDocker.sh
rm installDocker.sh
```

### Schritt 2: Einrichten der Konfiguration für Docker-Compose
Als nächstes richten Sie die Konfigurationen für Docker-Compose ein und stellen den Container bereit.
```sh
wget https://git.h2-invent.com/Meetling/Docker-Compose/raw/branch/main/setup.sh
bash setup.sh
rm setup.sh
```

### Schritt 3: Wechseln Sie in das Konfigurationsverzeichnis und starten Sie den Container
Wechseln Sie nun in das Konfigurationsverzeichnis und starten Sie den Docker-Container.
```sh
cd /opt/jitsi-admin
docker-compose up -d
```

### Schritt 4: DNS oder lokale Hosts-Datei einrichten
Um auf das Open Datenschutzcenter zuzugreifen, müssen Sie Ihre DNS-Einstellungen oder die lokale Hosts-Datei so anpassen, dass die Domain auf Ihren Server zeigt. Sie können Ihren DNS-Server verwenden, um die URL für das Open Datenschutzcenter hinzuzufügen, oder Sie fügen Ihren DNS-Eintrag in die lokale Datei auf Ihrem Computer ein.


### Schritt 5: Registrieren Sie Ihr Benutzerkonto
Nach Abschluss dieser Schritte sollten Sie in der Lage sein, mit einem beliebigen Browser auf die Anwendung (z.B. http://dev.domain.de) zuzugreifen. Auf dem Anmeldebildschirm der Anwendung können Sie auf „Registrieren“ klicken, um Ihren ersten Benutzer anzulegen. Nach der Registrierung werden Sie zur ODC-Anwendung weitergeleitet, um Ihre erste Firma anzulegen. fiÜbersetzt mit DeepL.com (kostenlose Version)rst Company.



# (Optional) Arbeitsverzeichnis
Das Setup-Skript wird Dateien in das Verzeichnis /opt/jitsi-admin klonen und hinzufügen.

Sie können den composer-Befehl innerhalb dieses Verzeichnisses erneut ausführen, um die Container zu aktualisieren oder die Variablen zu überprüfen, die zur Einrichtung der Container verwendet werden.

```sh
cd /opt/jitsi-admin 
```
Die folgenden Dateien sind wichtig und wurden mit dem Skript geändert und eingerichtet:
* .env.local
* docker.config
* docker-compose.yml

# (Optional) Zusätzliche benutzerdefinierte Konfigurationen hinzufügen

Um zusätzliche benutzerdefinierte Umgebungsvariablen hinzuzufügen, können Sie eine Datei .env.custom hinzufügen und dort Ihre Variablen einfügen.
Diese Datei wird vom Setup-Skript nicht verändert und wird in allen Containern verwendet, um die bestehenden .env und .env.local zu überschreiben
Alle Umgebungsvariablen können hier gefunden werden [Default ENV inside the Git Repo](https://github.com/H2-invent/jitsi-admin/blob/master/.env)
```sh
MAILER_DSN='smtps://<username>:<password>@<smtpHost>:<smtpPort>'
imprint=test
dataPrivacy=test
helpUrl=https://meetling.de/tutorial-helpcenter/
helpText='<a href=„https://meetling.de/tutorial-helpcenter/“ target=„_blank“>Handbuch/Tutorials/FAQ</a>'
helpUrlTeilnehmer=https://meetling.de/tutorial-helpcenter/
CRON_TOKEN=token
```

## (Optional) Endergebnis
Das folgende Endergebnis sollte vom Befehl docker-compose ausgegeben werden:
```sh
# docker-compose up -d
Erstellen des Netzwerks „jitsi-admin_external“ mit dem Standardtreiber
Erstellen des Netzwerks „jitsi-admin_internal“ mit dem Standardtreiber
Erstellen von jitsi-admin_traefik-ja_1 ... done
jitsi-admin_db-ja_1 anlegen ... erledigt
jitsi-admin_websocket-ja_1 erstellen ... erledigt
jitsi-admin_app-ja_1 erstellen ... fertig
jitsi-admin_keycloak-ja_1 erstellen ... fertig
```