# Jitsi Admin – Outlook-Plugin-API

Stand: 27. Oktober 2026

Die API stellt ein Zugriffstoken für einen angemeldeten Benutzer bereit, listet dessen verfügbare Konferenzserver auf, erstellt Konferenzräume mit optionalen Telefoneinwahldaten und widerruft das Zugriffstoken.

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
| `/api/v1/outlook/plugin/createConference` | `POST` | Konferenzraum erstellen | Header `Authorization: Bearer <token>`; Moderator ist der Tokenbenutzer |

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

Der Moderator wird mit `setModerator($user)` auf denselben Benutzer gesetzt, der anhand des Plugin-Tokens gefunden wurde. Serverberechtigung und Moderatorzuordnung verwenden damit dieselbe Identitätsquelle. Ein zusätzlicher Symfony-Security-Benutzer wird von dieser Methode für die Moderatorzuordnung nicht verwendet; weitere Zugangsvoraussetzungen können sich aus der Security-Konfiguration der Installation ergeben.

### Verhalten

1. Server anhand von `server_id` laden.
2. Die ersten sieben Zeichen des Authorization-Headers entfernen und den Benutzer anhand des verbleibenden Tokenwerts laden.
3. Serverberechtigung des Tokenbenutzers prüfen.
4. Einen neuen Raum mit einem generierten Namen anlegen.
5. Den über das Plugin-Token gefundenen Benutzer als Moderator setzen.
6. `public`, `totalOpenRooms` und `isFastConference` auf `true` setzen.
7. Den Raum speichern.
8. Falls `getJigasiNumberUrl()` einen truthy Wert liefert, diesen als JSON dekodieren und das Ergebnis unter `phone.numbers` ablegen; anschließend die Caller-ID aus `$room->getCallerRoom()->getCallerId()` unter `phone.dialIn` ergänzen.
9. Den Link über die Route `own_room_startPage` mit der Raum-UID generieren, durch `CreateHttpsUrl` verarbeiten und zusammen mit dem Raumnamen, der Raum-ID und `phone` zurückgeben.

Die detaillierte Bedeutung der Raumflags und die Zugangsbedingungen der Zielseite sind nicht aus diesem Controller allein ableitbar.

### Erfolgsantwort ohne Telefoneinwahldaten

HTTP 200; URL, Titel und ID sind illustrative Platzhalter:

```json
[
  {
    "url": "https://jitsi-admin.example.test/example-room-link",
    "title": "example-generated-room-name",
    "id": 23,
    "phone": []
  }
]
```

Die Antwort ist ein **Array mit einem Objekt**. Das Feld `phone` ist immer vorhanden, wenn diese Erfolgsantwort erreicht wird. Ohne konfigurierte Einwahldaten wird es als leeres JSON-Array `[]` ausgegeben.

| Feld | Bedeutung |
| --- | --- |
| `url` | Generierter Link zur Raum-Startseite; unverändert verwenden |
| `title` | Name des erzeugten Raums aus `getName()` |
| `id` | ID der neuen Konferenz aus `getId()`; im Beispiel eine Zahl |
| `phone` | Telefoneinwahldaten als Objekt, sofern vorhanden; sonst `[]`. Bei einer gefangenen Exception kann das Objekt unvollständig sein. |

Der konkrete Typ von `id` ergibt sich aus dem Entity-Getter; der Controller nimmt keine Typumwandlung vor. Die tatsächliche URL-Struktur hängt von der Routendefinition und dem URL-Service ab. Sie darf nicht aus dem Beispiel abgeleitet werden. Die Raum-UID sowie separate Moderator- und Teilnehmerlinks werden nicht als eigene Felder zurückgegeben.

### Telefoneinwahlnummern

#### Konfiguration am Server

Die Einwahldaten werden aus dem Rückgabewert von `$server->getJigasiNumberUrl()` gelesen. Trotz des Methodennamens behandelt dieser Controller den Wert als **JSON-Zeichenfolge** und führt keinen HTTP-Abruf aus. Für das bereitgestellte Schema kann die Konfiguration so aussehen:

```json
{
  "message": "Einwahlnummern",
  "numbers": {
    "DE": "04122/012345",
    "CH": "04122/012345",
    "Zentrale": "04122/067890"
  },
  "numbersEnabled": true
}
```

| Konfigurationsfeld | Bedeutung im bereitgestellten Schema |
| --- | --- |
| `message` | Anzeigetext für die Einwahlnummern |
| `numbers` | Dynamisches Objekt mit beliebig vielen Einträgen: Jeder Schlüssel ist die frei gewählte Bezeichnung einer Telefonnummer, der zugehörige Wert die Telefonnummer als Zeichenfolge. |
| `numbers["<Bezeichnung>"]` | Telefonnummer zur jeweiligen Bezeichnung; beispielsweise `DE`, `CH`, `Zentrale` oder eine andere konfigurierte Bezeichnung. |
| `numbersEnabled` | Aktivierungskennzeichen der Konfiguration; dieser Controller wertet es nicht aus |

`DE` und `CH` sind ausschließlich Beispielbezeichnungen. Die Schlüssel müssen keine Ländercodes sein und sind nicht auf eine vorgegebene Auswahl beschränkt. Jeder Schlüssel dient als Bezeichnung der zugehörigen Nummer. Die Anzahl der Einträge ist nicht festgelegt; weitere Bezeichnungen und Telefonnummern können ergänzt werden.

Dies ist das bereitgestellte Konfigurationsschema, keine vom Controller erzwungene Validierung. Der Controller dekodiert den Wert mit `json_decode()` und übernimmt das vollständige Ergebnis. Er prüft weder die Felder noch deren Typen und normalisiert keine Telefonnummern. Die Telefonnummern sind Beispiele und müssen für die jeweilige Installation konfiguriert werden.

#### Erfolgsantwort mit Einwahlnummern

Für die obige Konfiguration und eine beispielhafte Caller-ID `12345678` wird folgende Antwort geliefert:

```json
[
  {
    "url": "https://jitsi-admin.example.test/example-room-link",
    "title": "example-generated-room-name",
    "id": 23,
    "phone": {
      "numbers": {
        "message": "Einwahlnummern",
        "numbers": {
          "DE": "04122/012345",
          "CH": "04122/012345",
          "Zentrale": "04122/067890"
        },
        "numbersEnabled": true
      },
      "dialIn": "12345678"
    }
  }
]
```

**Die doppelte Verschachtelung von `numbers` entspricht der Implementierung:** Unter `phone.numbers` steht das gesamte dekodierte Konfigurationsobjekt. Die einzelnen Telefonnummern sind deshalb über `phone.numbers.numbers["<Bezeichnung>"]` erreichbar. `<Bezeichnung>` steht dabei für den jeweiligen tatsächlichen Schlüssel, etwa `DE`, `CH` oder `Zentrale`, und ist kein festes Feld.

| Antwortfeld innerhalb eines Konferenzobjekts | Herkunft und Bedeutung |
| --- | --- |
| `phone.numbers` | Vollständiges Ergebnis von `json_decode($server->getJigasiNumberUrl())`; beim bereitgestellten Schema ein Objekt |
| `phone.numbers.message` | Anzeigetext aus der Konfiguration |
| `phone.numbers.numbers` | Dynamische Zuordnung frei gewählter Bezeichnungen zu Telefonnummern aus der Konfiguration |
| `phone.numbers.numbers["<Bezeichnung>"]` | Telefonnummer für den jeweiligen tatsächlichen Schlüssel; die Anzahl und die Bezeichnungen der Einträge sind nicht festgelegt. |
| `phone.numbers.numbersEnabled` | Unverändert übernommenes Aktivierungskennzeichen |
| `phone.dialIn` | Caller-ID des erzeugten Raums aus `getCallerRoom()->getCallerId()`; im Beispiel eine Zeichenfolge |

`phone.dialIn` ist die raumbezogene Caller-ID und keine zusätzliche Telefonnummer. Der Controller gibt sie ohne Typumwandlung zurück. Das genaue Wahlverfahren, etwa erforderliche Trennzeichen oder eine abschließende Taste, ist im bereitgestellten Controller nicht definiert.

#### Fehlende oder fehlerhafte Einwahldaten

| Fall | Verhalten des aktuellen Controllers |
| --- | --- |
| Keine Einwahlkonfiguration, etwa `null` oder eine leere Zeichenfolge | `phone` bleibt `[]`; `getCallerRoom()` wird in diesem Zweig nicht aufgerufen. |
| Gültige Konfiguration mit `numbersEnabled: false` | Die Konfiguration und die Caller-ID werden trotzdem zurückgegeben, sofern deren Ermittlung gelingt. Das Flag unterdrückt die Ausgabe nicht. |
| Ungültiges JSON | `json_decode()` liefert `null`, ohne eine Exception auszulösen. Bei erfolgreicher Caller-Abfrage enthält `phone` die Felder `numbers: null` und `dialIn`; dieser JSON-Fehler wird nicht protokolliert. |
| Eine `\Exception` beim Ermitteln der Einwahldaten | Die Exception-Nachricht wird mit `logger->error()` protokolliert. Bereits gesetzte Felder bleiben erhalten; die Verarbeitung setzt anschließend mit der URL-Erzeugung fort. |
| Kein Caller-Objekt, sodass `getCallerId()` auf `null` aufgerufen wird | Der daraus entstehende `\Error` wird von `catch (\Exception)` nicht abgefangen. Die normale JSON-Erfolgsantwort ist in diesem Fall nicht zugesichert. |

Beispiel für eine teilweise gefüllte Antwort, wenn `numbers` bereits gesetzt wurde und anschließend eine `\Exception` beim Caller-Zugriff auftritt:

```json
{
  "numbers": {
    "message": "Einwahlnummern",
    "numbers": {
      "DE": "04122/012345",
      "CH": "04122/012345",
      "Zentrale": "04122/067890"
    },
    "numbersEnabled": true
  }
}
```

Dieses Beispiel zeigt nur den Wert des Feldes `phone`; `dialIn` fehlt. Eine abgefangene Exception in diesem Block führt nicht zu einer eigenen fachlichen Fehlerantwort. Da der Raum vor dem Ermitteln der Einwahldaten gespeichert wird, kann er auch bei einem nachfolgenden Fehler bereits existieren.

#### Verwendung im Outlook-Plugin

Clients müssen sowohl `phone: []` als auch ein gegebenenfalls unvollständiges `phone`-Objekt verarbeiten können. Für das bereitgestellte Schema können sie den Anzeigetext aus `phone.numbers.message`, die Telefonnummern aus `phone.numbers.numbers` und die Caller-ID aus `phone.dialIn` übernehmen. Der Client muss alle Einträge von `phone.numbers.numbers` dynamisch durchlaufen und jeweils den Schlüssel als Bezeichnung sowie den Wert als Telefonnummer verwenden. Er darf keine feste Liste von Bezeichnungen wie `DE` oder `CH` voraussetzen. Vor der Anzeige muss er prüfen, ob die Felder vorhanden sind und die erwarteten Typen haben.

Soll die Oberfläche `numbersEnabled: false` berücksichtigen, muss der Client das Flag selbst auswerten. Der Controller filtert die Einwahldaten nicht anhand dieses Werts. Ein bestimmter Wählstring lässt sich aus dem Controller allein nicht ableiten.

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

Nach einem Timeout oder Verbindungsabbruch kann der Raum bereits angelegt sein. Das gilt auch bei einem nicht abgefangenen Fehler während der Ermittlung der Einwahldaten oder bei einem Fehler während der URL-Erzeugung, da der Raum vorher gespeichert wird. Automatische Wiederholungen können daher zusätzliche Räume erzeugen.

Diese API bietet keinen Endpunkt, um einen solchen Request anhand einer Request-ID nachzuschlagen oder den erzeugten Raum zu löschen.

## Typischer Ablauf

1. Einen Benutzer über den vorgesehenen Anmeldeweg der Installation authentifizieren.
2. Über `/room/outlook/plugin/outlooklogin` dessen Token und Anzeigenamen abrufen.
3. Über `/api/v1/outlook/plugin/server` mit `Authorization: Bearer <token>` die verfügbaren Server laden.
4. Einen Server auswählen.
5. Über `/api/v1/outlook/plugin/createConference` mit `Authorization: Bearer <token>` und `server_id` einen Raum erstellen; der Tokenbenutzer wird als Moderator gesetzt.
6. Die zurückgegebene URL verwenden und bei vorhandenen Einwahldaten die Telefonnummern sowie die Caller-ID für den Termintext aufbereiten.
7. Bei Bedarf das Token über `/api/v1/outlook/plugin/logout` mit `Authorization: Bearer <token>` widerrufen.

Die API erstellt oder versendet keine Outlook-Termine. Sie nimmt keine Outlook-Teilnehmerlisten entgegen und synchronisiert keine Terminänderungen.

## Bekannte Einschränkungen

| Bereich | Aktueller Stand |
| --- | --- |
| Uneinheitliche Fehlermeldungen | Login verwendet `No user loged in`, Logout `No user loged found`; Serverliste und Konferenzerstellung verwenden bei fehlendem Tokenbenutzer `User not found`. |
| Header-Validierung | Die ersten sieben Zeichen werden ungeprüft entfernt. Fehlende Header, falsche Präfixe und leere Tokens haben keinen expliziten Validierungs- oder Fehlervertrag. |
| Moderatoridentität | Serverberechtigung und Moderatorzuordnung verwenden im aktuellen `OutlookPluginController` denselben Tokenbenutzer. Weitere Security-Anforderungen hängen von der Installation ab. |
| Fehlerstatus | Explizite fachliche Fehler werden mit HTTP 200 zurückgegeben. |
| Authentifizierung und Browserzugriff | Login-Verfahren, CORS, Cookies und gegebenenfalls CSRF-Schutz ergeben sich aus der weiteren Anwendungskonfiguration. |
| Tokenverwaltung | Kein Refresh-Endpunkt und keine gerätespezifische Tokenverwaltung im Controller. |
| Raumverwaltung | Keine Endpunkte zum Auflisten, Aktualisieren oder Löschen von Räumen in diesem Controller. |
| Einwahlkonfiguration | Keine Schema- oder Feldvalidierung; `numbersEnabled` wird unverändert ausgegeben, aber nicht ausgewertet. |
| Einwahlantwort | `phone` ist ohne Konfiguration `[]`, sonst gegebenenfalls ein unvollständiges Objekt; die dynamische Zuordnung von Bezeichnungen zu Telefonnummern liegt unter `phone.numbers.numbers`. |
| Einwahlfehler | Ungültiges JSON löst hier keine Exception aus; `catch (\Exception)` erfasst keine `\Error`-Instanzen. |

## Quellen und Prüfstand

Grundlage ist die bereitgestellte Bestandsdokumentation mit Stand vom 20. Oktober 2026. Die Angaben zum `OutlookPluginController`, insbesondere Moderatorzuordnung und Telefoneinwahldaten, wurden anhand des in dieser Unterhaltung bereitgestellten Controllercodes am 27. Oktober 2026 aktualisiert. Die Bedeutung der Nummernschlüssel als frei wählbare Bezeichnungen sowie die erweiterbare Anzahl der Einträge wurden anhand der ergänzenden Angaben des Nutzers präzisiert. Der Code des `OutlookPluginLoginController` liegt für diese Überarbeitung nicht vor; dessen Beschreibung wurde aus der Bestandsdokumentation übernommen und nicht erneut am Code geprüft. Die API-Pfade ergeben sich aus den Klassen- und Methodenattributen. Eine zusätzliche Routing-Konfiguration außerhalb dieser Klassen liegt nicht vor.

1. [Symfony Routing – Matching HTTP Methods](https://symfony.com/doc/current/routing.html#matching-http-methods): Festlegen zulässiger HTTP-Methoden über die Route-Option `methods`.
2. [Symfony HttpFoundation](https://symfony.com/doc/current/components/http_foundation.html): Verarbeitung von Requestdaten und explizites Einlesen von JSON.

Laut Bestandsdokumentation wurde die Framework-Dokumentation am 20. Oktober 2026 eingesehen; bei dieser Überarbeitung wurde sie nicht erneut geprüft. Die konkret installierte Symfony-Version ist unbekannt. Request- und Response-Beispiele sind aus dem Code abgeleitet und nicht gegen eine laufende Installation verifiziert.
