# Jitsi Admin – Outlook-Plugin-API

Stand: 20. Oktober 2026

Die API stellt ein Zugriffstoken für einen angemeldeten Benutzer bereit, listet dessen verfügbare Konferenzserver auf, erstellt Konferenzräume und widerruft das Zugriffstoken.

Diese Dokumentation beschreibt die getrennten Controller `OutlookPluginLoginController` und `OutlookPluginController` mit festgelegten HTTP-Methoden, Bearer-Token im Authorization-Header und expliziten Fehlerantworten für fehlende Benutzer bei Login und Logout. Die Endpunkte wurden nicht live getestet. Vorgelagerte Authentifizierung, CORS-Regeln und weitere Anwendungskonfigurationen sind nicht Bestandteil des vorliegenden Codes.

## Basisadresse

```text
https://<installation>
```

`<installation>` steht für die Adresse der Jitsi-Admin-Installation einschließlich eines gegebenenfalls vorhandenen Installationspfads. Die unten angegebenen vollständigen Endpunktpfade werden an diese Installationsadresse angehängt. Der Login-Controller hat den Klassenpräfix `/room/outlook/plugin`; der API-Controller hat den Klassenpräfix `/api/v1/outlook/plugin`. Der Login ist kein Endpunkt unter dem API-Präfix. Ein zusätzlicher Routing-Präfix außerhalb des Controllers ist hier nicht berücksichtigt.

Beispieladressen und Zugangsdaten in dieser Dokumentation sind Platzhalter.

## Endpunktübersicht

| Endpunkt | HTTP-Methode | Zweck | Identifizierung im Controller |
| --- | --- | --- | --- |
| `/room/outlook/plugin/outlooklogin` | `GET` | Zugriffstoken abrufen oder erzeugen | Bereits authentifizierter Symfony-Benutzer |
| `/api/v1/outlook/plugin/logout` | `GET` | Zugriffstoken widerrufen | Header `Authorization: Bearer <token>` |
| `/api/v1/outlook/plugin/server` | `GET` | Verfügbare Server auflisten | Header `Authorization: Bearer <token>` |
| `/api/v1/outlook/plugin/createConference` | `POST` | Konferenzraum erstellen | Header `Authorization: Bearer <token>`; zusätzlicher Symfony-Kontext für die Moderatorzuordnung |

**HTTP-Methoden:** Die Methoden in der Tabelle sind in den Route-Attributen über `methods` festgelegt. Sie sind Teil des API-Vertrags. [1] Login kann ein Token anlegen und Logout widerruft ein Token; beide Operationen werden in dieser Implementierung per GET aufgerufen.

## Zusammensetzung der Routen

| Controller | Klassenpräfix | Methodenpfad | Vollständiger Pfad |
| --- | --- | --- | --- |
| `OutlookPluginLoginController` | `/room/outlook/plugin` | `/outlooklogin` | `/room/outlook/plugin/outlooklogin` |
| `OutlookPluginController` | `/api/v1/outlook/plugin` | `/logout` | `/api/v1/outlook/plugin/logout` |
| `OutlookPluginController` | `/api/v1/outlook/plugin` | `/server` | `/api/v1/outlook/plugin/server` |
| `OutlookPluginController` | `/api/v1/outlook/plugin` | `/createConference` | `/api/v1/outlook/plugin/createConference` |

Der Login wird somit weder unter `/api/v1/outlook/plugin/outlooklogin` noch unter `/room/outlook/plugin/login` angeboten. Die Methodenattribute enthalten nur die jeweiligen Teilpfade; den Klassenpräfix nicht nochmals in den Methodenpfad schreiben.

Beide Klassen verwenden den Namenspräfix `app_outlook_plugin`. Daraus ergeben sich ohne zusätzlich eingefügten Unterstrich folgende Routennamen:

| Aktion | Symfony-Routenname |
| --- | --- |
| Login | `app_outlook_pluginlogin` |
| Logout | `app_outlook_pluginlogout` |
| Serverliste | `app_outlook_pluginserver` |
| Konferenzerstellung | `app_outlook_plugincreateConference` |

Die vollständigen Namen sind untereinander verschieden. Routen anderer Controller oder zusätzliche Importpräfixe sind hier nicht berücksichtigt. Die internen Routennamen sind keine URLs.

## Authentifizierung

### Zugriffstoken abrufen

`/room/outlook/plugin/outlooklogin` verwendet den bereits authentifizierten Symfony-Benutzer. Der Endpunkt nimmt keine Zugangsdaten entgegen und führt selbst keine Benutzeranmeldung durch. Wie der Symfony-Benutzer authentifiziert wird, ergibt sich aus der Security-Konfiguration der Installation.

### Token übermitteln

Für `/api/v1/outlook/plugin/logout`, `/api/v1/outlook/plugin/server` und `/api/v1/outlook/plugin/createConference` wird einheitlich der folgende Header verwendet:

```http
Authorization: Bearer <token>
```

`<token>` ist der von `/room/outlook/plugin/outlooklogin` zurückgegebene Tokenwert. Das Präfix `Bearer ` wird nur beim Senden ergänzt; das JSON-Feld `token` enthält es nicht. Der frühere separate Header `token` wird nicht mehr ausgewertet.

Der Controller entfernt mit `substr($request->headers->get('Authorization'), 7)` die ersten sieben Zeichen und verwendet den verbleibenden Wert für die Benutzersuche. Er prüft dabei nicht, ob das entfernte Präfix tatsächlich `Bearer ` lautet. Clients müssen trotzdem das oben dokumentierte Format verwenden. Ein Token-Header setzt durch den gezeigten Controller allein keinen Symfony-Security-Benutzer.

Clients müssen einen nicht leeren Tokenwert nach `Bearer ` übermitteln. Für fehlende Header, falsche Präfixe und leere Tokens gibt es keine ausdrückliche Eingabevalidierung. Eine bestimmte JSON-Fehlerantwort ist für solche Eingaben nicht zugesichert.

Zusätzliche Zugangsvoraussetzungen durch Firewall oder andere Anwendungskomponenten sind nicht aus dem Controller ersichtlich.

### Token-Lebenszyklus

- Ein vorhandenes, nicht leeres Token wird bei erneutem `/room/outlook/plugin/outlooklogin` wiederverwendet.
- Fehlt ein solches Token, erzeugt und speichert der Controller eines.
- Die beiden Controller implementieren keine Ablaufzeit und keinen Refresh-Endpunkt. Etwaige Regeln außerhalb des Controllers sind unbekannt.
- `/api/v1/outlook/plugin/logout` setzt das Token des über den Header gefundenen Benutzers auf `null`.
- Alle Clients, die denselben Tokenwert verwenden, verlieren dadurch dessen Nutzbarkeit für weitere erfolgreiche Tokenabfragen.
- Der Logout beendet im gezeigten Code keine Symfony-Web-Sitzung und löscht keine Konferenzräume.

Das Token sollte als undurchsichtige Zeichenfolge behandelt und ausschließlich über HTTPS übertragen werden. Es gehört weder in Termintexte noch in URLs oder Anwendungslogs.

## Allgemeines Antwortformat

Die expliziten Antworten beider Controller haben den Inhaltstyp `application/json` und den Status **HTTP 200**. Dies gilt auch für die unten dokumentierten fachlichen Fehler.

Eine fachliche Fehlerantwort hat folgende Form:

```json
{
  "error": true,
  "reason": "User not found"
}
```

Ein HTTP-Status von 200 allein bestätigt deshalb keinen fachlichen Erfolg. Clients müssen zusätzlich den Antwortinhalt auswerten.

Authentifizierungsfehler, Exceptions, Proxyfehler und Weiterleitungen können andere Statuscodes oder Antwortformate liefern. Für diese Fälle definiert der Controller keinen einheitlichen JSON-Vertrag.

## 1. Zugriffstoken abrufen

### Aufruf

```http
GET /room/outlook/plugin/outlooklogin HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
```

Der erforderliche Symfony-Authentifizierungskontext ist im Beispiel nicht dargestellt.

### Voraussetzungen und Parameter

- Ein authentifizierter Symfony-Benutzer muss verfügbar sein.
- Keine Query- oder Body-Parameter erforderlich.
- Ein Plugin-Token wird an diesem Endpunkt nicht ausgewertet.

### Verhalten

Falls der Benutzer noch kein truthy Plugin-Token besitzt, wird es mit `md5(uniqid($user->getUid(), true))` erzeugt und gespeichert. Andernfalls wird das vorhandene Token zurückgegeben.

### Erfolgsantwort

HTTP 200:

```json
{
  "token": "0123456789abcdef0123456789abcdef",
  "name": "Erika Musterfrau"
}
```

| Feld | Bedeutung |
| --- | --- |
| `token` | Zugriffstoken des Benutzers |
| `name` | Vorname und Nachname, verbunden durch ein Leerzeichen |

Der Name wird nicht ausdrücklich getrimmt und ist keine stabile Benutzer-ID.

### Fehlerverhalten

Ist kein Symfony-Benutzer angemeldet, antwortet der Controller mit HTTP 200:

```json
{
  "error": true,
  "reason": "No user loged in"
}
```

Der Wortlaut einschließlich der Schreibweise `loged` entspricht der Implementierung. Eine vorgeschaltete Authentifizierung kann den Request bereits vor Erreichen des Controllers abweisen oder umleiten.

## 2. Zugriffstoken widerrufen

### Aufruf

```http
GET /api/v1/outlook/plugin/logout HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
Authorization: Bearer 0123456789abcdef0123456789abcdef
```

### Parameter

| Name | Position | Anforderung |
| --- | --- | --- |
| `Authorization` | HTTP-Header | Format `Bearer <token>` mit gültigem, nicht leerem Plugin-Token |

Keine Query- oder Body-Parameter erforderlich.

### Verhalten

1. Die ersten sieben Zeichen des Authorization-Headers werden entfernt; mit dem verbleibenden Tokenwert wird der Benutzer anhand von `outlookPluginToken` gesucht.
2. Wird kein Benutzer gefunden, wird die unten dokumentierte Fehlerantwort zurückgegeben.
3. Ist dessen Token truthy, wird es auf `null` gesetzt und die Änderung gespeichert.
4. Der resultierende Tokenwert wird zurückgegeben.

Der abzumeldende Benutzer wird in dieser Methode über das übermittelte Token bestimmt, nicht über `getUser()`. Ob die Installation zusätzlich eine Symfony-Anmeldung verlangt, hängt von ihrer Security-Konfiguration ab.

### Erfolgsantwort

Nach Widerruf eines gültigen Tokens, HTTP 200:

```json
{
  "token": null
}
```

Nach bestätigtem Erfolg können Clients ihre lokale Kopie des Tokens entfernen. Das reine lokale Löschen eines Tokens widerruft es nicht auf dem Server.

### Fehlerverhalten

Wird zum übermittelten Token kein Benutzer gefunden, antwortet der Controller mit HTTP 200:

```json
{
  "error": true,
  "reason": "No user loged found"
}
```

Der Wortlaut `No user loged found` entspricht exakt der Implementierung und unterscheidet sich von `User not found` bei den anderen Endpunkten.

Ein wiederholter Logout mit einem bereits widerrufenen Token führt ebenfalls zu dieser Fehlerantwort, sofern diesem Tokenwert kein Benutzer mehr zugeordnet ist. Der Aufruf liefert dann keine erneute Erfolgsbestätigung. Ein fehlender Header wird weiterhin nicht ausdrücklich geprüft; siehe „Bekannte Einschränkungen“.

## 3. Verfügbare Server auflisten

### Aufruf

```http
GET /api/v1/outlook/plugin/server HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
Authorization: Bearer 0123456789abcdef0123456789abcdef
```

### Parameter

| Name | Position | Anforderung |
| --- | --- | --- |
| `Authorization` | HTTP-Header | Format `Bearer <token>` mit gültigem, nicht leerem Plugin-Token |

Keine Query- oder Body-Parameter erforderlich.

### Erfolgsantwort

HTTP 200:

```json
[
  {
    "id": 10,
    "name": "Konferenzserver Berlin"
  },
  {
    "id": 20,
    "name": "Konferenzserver Hamburg"
  }
]
```

| Feld | Bedeutung |
| --- | --- |
| `id` | Server-ID aus `getId()`; zur Konferenzerstellung als `server_id` übermitteln |
| `name` | Anzeigename aus `getServerName()` |

Die numerischen IDs und Namen sind Beispiele. Ihre konkreten Typen ergeben sich aus den Entity-Definitionen, die nicht vorliegen.

Sind dem Benutzer keine verfügbaren Server zugeordnet, wird ein leeres Array zurückgegeben:

```json
[]
```

Ein leeres Array ist eine erfolgreiche Antwort. Sortierung und Pagination sind im Controller nicht definiert.

### Fehlerantwort

Kein Benutzer zum Tokenwert gefunden, HTTP 200:

```json
{
  "error": true,
  "reason": "User not found"
}
```

## 4. Konferenzraum erstellen

### Aufruf

```http
POST /api/v1/outlook/plugin/createConference HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer 0123456789abcdef0123456789abcdef

server_id=10
```

### Parameter

| Name | Position | Anforderung |
| --- | --- | --- |
| `Authorization` | HTTP-Header | Format `Bearer <token>` mit gültigem, nicht leerem Plugin-Token |
| `server_id` | URL-kodiertes Formularfeld | ID eines für den Tokenbenutzer verfügbaren Servers |

`server_id` wird mit `$request->get('server_id')` gelesen. Für POST-Aufrufe wird `application/x-www-form-urlencoded` empfohlen. Ein JSON-Body ist kein zugesicherter Request-Vertrag: Der Controller liest JSON nicht explizit über `toArray()` oder `getPayload()` ein. [2]

Weitere Felder wie Titel, Beginn, Ende, Zeitzone, Teilnehmer oder Terminbeschreibung werden von dieser Methode nicht ausgewertet.

### Berechtigung und Moderator

Der ausgewählte Server muss in der von `getServersFromUser($user)` gelieferten Liste des Tokenbenutzers enthalten sein.

**Die Moderatorzuordnung verwendet eine andere Identitätsquelle:** Der Moderator wird auf `$this->getUser()` gesetzt. Die Methode gleicht diesen Symfony-Benutzer nicht mit dem Tokenbenutzer ab. Ein Token allein garantiert daher keine korrekte Moderatorzuordnung. Ohne Symfony-Benutzer wird `null` an `setModerator()` übergeben; die Folgen hängen von Entity und weiteren Diensten ab.

### Verhalten

1. Server anhand von `server_id` laden.
2. Die ersten sieben Zeichen des Authorization-Headers entfernen und den Benutzer anhand des verbleibenden Tokenwerts laden.
3. Serverberechtigung des Tokenbenutzers prüfen.
4. Einen neuen Raum mit einem generierten Namen anlegen.
5. Den Symfony-Benutzer als Moderator setzen.
6. `public`, `totalOpenRooms` und `isFastConference` auf `true` setzen.
7. Den Raum speichern.
8. Den Link über die Route `own_room_startPage` mit der Raum-UID generieren, durch `CreateHttpsUrl` verarbeiten und zusammen mit dem Raumnamen zurückgeben.

Die detaillierte Bedeutung der Raumflags und die Zugangsbedingungen der Zielseite sind nicht aus diesem Controller allein ableitbar.

### Erfolgsantwort

HTTP 200; Pfad und Titel sind illustrative Platzhalter:

```json
[
  {
    "url": "https://jitsi-admin.example.test/example-room-link",
    "title": "example-generated-room-name"
    "id": "23"

  }
]
```

Die Antwort ist ein **Array mit einem Objekt**.

| Feld | Bedeutung |
| --- | --- |
| `url` | Generierter Link zur Raum-Startseite; unverändert verwenden |
| `title` | Name des erzeugten Raums aus `getName()` |
| `id` | ID der neuen Konferenz als Integer` |

Die tatsächliche URL-Struktur hängt von der Routendefinition und dem URL-Service ab. Sie darf nicht aus dem Beispiel abgeleitet werden. Separate Raum-IDs, UIDs oder unterschiedliche Moderator- und Teilnehmerlinks werden nicht zurückgegeben.

### Fehlerantworten

Alle folgenden fachlichen Fehler verwenden HTTP 200 und die Objektform `{"error":true,"reason":"…"}`.

| `reason` | Bedeutung |
| --- | --- |
| `Server not found` | Es wurde kein Server zur übergebenen ID gefunden. |
| `User not found` | Es wurde kein Benutzer zum übergebenen Tokenwert gefunden. |
| `Server not allowed for user` | Der Server gehört nicht zu den verfügbaren Servern des Tokenbenutzers. |

Die Prüfung erfolgt in dieser Reihenfolge. Für fehlende oder ungeeignet typisierte Eingaben ist keine explizite Validierung vorhanden; eine bestimmte JSON-Fehlerantwort ist für solche Fälle nicht garantiert.

### Wiederholungen und unklarer Ausgang

Jeder erfolgreiche Aufruf erstellt einen neuen Raum. Ein Idempotenzschlüssel ist nicht implementiert.

Nach einem Timeout oder Verbindungsabbruch kann der Raum bereits angelegt sein. Das gilt auch bei einem Fehler während der URL-Erzeugung, da der Raum vorher gespeichert wird. Automatische Wiederholungen können daher zusätzliche Räume erzeugen.

Diese API bietet keinen Endpunkt, um einen solchen Request anhand einer Request-ID nachzuschlagen oder den erzeugten Raum zu löschen.

## Typischer Ablauf

1. Einen Benutzer über den vorgesehenen Anmeldeweg der Installation authentifizieren.
2. Über `/room/outlook/plugin/outlooklogin` dessen Token und Anzeigenamen abrufen.
3. Über `/api/v1/outlook/plugin/server` mit `Authorization: Bearer <token>` die verfügbaren Server laden.
4. Einen Server auswählen.
5. Über `/api/v1/outlook/plugin/createConference` mit `Authorization: Bearer <token>` und `server_id` einen Raum erstellen; dabei die zusätzliche Moderator-/Security-Anforderung beachten.
6. Die zurückgegebene URL verwenden.
7. Bei Bedarf das Token über `/api/v1/outlook/plugin/logout` mit `Authorization: Bearer <token>` widerrufen.

Die API erstellt oder versendet keine Outlook-Termine. Sie nimmt keine Outlook-Teilnehmerlisten entgegen und synchronisiert keine Terminänderungen.

## Bekannte Einschränkungen

| Bereich | Aktueller Stand |
| --- | --- |
| Uneinheitliche Fehlermeldungen | Login verwendet `No user loged in`, Logout `No user loged found`; Serverliste und Konferenzerstellung verwenden bei fehlendem Tokenbenutzer `User not found`. |
| Header-Validierung | Die ersten sieben Zeichen werden ungeprüft entfernt. Fehlende Header, falsche Präfixe und leere Tokens haben keinen expliziten Validierungs- oder Fehlervertrag. |
| Moderatoridentität | Serverberechtigung und Moderatorzuordnung verwenden unterschiedliche Benutzerquellen ohne Gleichheitsprüfung. |
| Fehlerstatus | Explizite fachliche Fehler werden mit HTTP 200 zurückgegeben. |
| Authentifizierung und Browserzugriff | Login-Verfahren, CORS, Cookies und gegebenenfalls CSRF-Schutz ergeben sich aus der weiteren Anwendungskonfiguration. |
| Tokenverwaltung | Kein Refresh-Endpunkt und keine gerätespezifische Tokenverwaltung im Controller. |
| Raumverwaltung | Keine Endpunkte zum Auflisten, Aktualisieren oder Löschen von Räumen in diesem Controller. |

## Quellen und Prüfstand

Die Endpunktbeschreibung basiert auf den bereitgestellten Klassen `OutlookPluginLoginController` und `OutlookPluginController` vom 20. Oktober 2026. Die Pfade werden aus den jeweiligen Klassen- und Methodenattributen zusammengesetzt. Eine zusätzliche Routing-Konfiguration außerhalb dieser Klassen liegt nicht vor.

1. [Symfony Routing – Matching HTTP Methods](https://symfony.com/doc/current/routing.html#matching-http-methods): Festlegen zulässiger HTTP-Methoden über die Route-Option `methods`.
2. [Symfony HttpFoundation](https://symfony.com/doc/current/components/http_foundation.html): Verarbeitung von Requestdaten und explizites Einlesen von JSON.

Die Framework-Dokumentation wurde am 20. Oktober 2026 eingesehen. Die konkret installierte Symfony-Version ist unbekannt. Request- und Response-Beispiele sind aus dem Code abgeleitet und nicht gegen eine laufende Installation verifiziert.
