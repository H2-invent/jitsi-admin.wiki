# Jitsi Admin – API-Vertrag für das Outlook-Plugin

Stand: 20. Oktober 2026. Grundlage: der zuletzt im Gespräch bereitgestellte `OutlookPluginController` mit `EntityManagerInterface`, `logout()`, dem zusätzlichen Login-Feld `name` und der Zielroute `own_room_startPage`.

Ziel: Codex soll anhand dieser Dokumentation einen API-Client und die Workflows des späteren Outlook-Plugins planen und implementieren können.

## 1. Geltungsbereich und Verlässlichkeit

**Ist-Verhalten** bezeichnet direkt aus dem bereitgestellten Controller ableitbares Verhalten. **Client-Konvention** und **Workflow-Vorgabe** sind Empfehlungen für die Plugin-Implementierung, keine zusätzlichen Backend-Funktionen. **Offen** bezeichnet nicht durch den Ausschnitt belegte Eigenschaften.

Die Anwendung wurde nicht gestartet und kein Endpunkt live getestet. Nicht vorliegend sind insbesondere Security-/Firewall-Konfiguration, CORS-Konfiguration, Entity-Mappings, Service-Implementierungen, Symfony-Version und die Definition von `own_room_startPage`. Aussagen über deren konkretes Verhalten können nicht sicher bestätigt werden.

Die dokumentierten Pfade ergeben sich aus den Controller-Attributen. Ein zusätzlicher Installations- oder Routing-Präfix außerhalb des Controllers muss in der Basisadresse berücksichtigt werden.

## 2. Kurzvertrag für Codex

- API-Präfix: `/room/outlook/plugin`.
- `/login` stellt ein Plugin-Token für den bereits über Symfony authentifizierten Benutzer bereit. Es ist kein Benutzername-/Passwort-Login.
- `/logout` widerruft das Plugin-Token des über Symfony authentifizierten Benutzers. Es beendet im gezeigten Code nicht dessen Web-Sitzung.
- `/server` erwartet den unveränderten Tokenwert im Header `Authorization`, **ohne `Bearer `**.
- `/createConference` erwartet den unveränderten Tokenwert im Header `token`.
- `server_id` als URL-kodiertes Formularfeld senden. JSON-Request-Bodies werden im Controller nicht explizit eingelesen.
- Alle expliziten JSON-Antworten dieses Controllers verwenden HTTP **200**, auch fachliche Fehler. Zusätzlich den JSON-Inhalt auswerten.
- Die erfolgreiche Konferenzerstellung liefert ein **Array mit einem Objekt**, kein einzelnes Objekt.
- Die zurückgegebene `url` unverändert verwenden. Den Pfad nicht aus Raum-ID, Titel oder UID selbst zusammensetzen.
- Eine reine Token-Anmeldung für die Konferenzerstellung ist nicht vollständig belegt: Der Moderator kommt aus `$this->getUser()`, nicht aus dem per Header gefundenen Benutzer.
- Für die Raumerstellung gibt es keinen sichtbaren Idempotenzmechanismus. Nach unklarem Ausgang nicht automatisch erneut erstellen.

## 3. Basisadresse, Methoden und Transport

`installationBaseUrl` ist die konfigurierte Adresse der Jitsi-Admin-Installation einschließlich eines eventuellen Installationspfads, ohne abschließenden Schrägstrich.

Beispieladresse, keine reale Zielinstallation:

```text
installationBaseUrl = https://jitsi-admin.example.test
apiBaseUrl          = https://jitsi-admin.example.test/room/outlook/plugin
```

Keines der Route-Attribute schränkt die HTTP-Methode mit `methods` ein. Symfony-Routen akzeptieren ohne diese Einschränkung grundsätzlich beliebige HTTP-Methoden; vorgelagerte Regeln können dies ändern. Die folgende Methodenauswahl ist daher eine **Client-Konvention**, kein im Controller erzwungener Vertrag [S1].

| Zweck | Relativer API-Pfad | Client-Konvention | Identität im Controller |
| --- | --- | --- | --- |
| Token abrufen/anlegen | `/login` | `POST` | Symfony-Benutzer aus `getUser()` |
| Token widerrufen | `/logout` | `POST` | Symfony-Benutzer aus `getUser()` |
| Verfügbare Server laden | `/server` | `GET` | Tokenwert aus `Authorization` |
| Konferenz anlegen | `/createConference` | `POST` | Tokenbenutzer für Berechtigung; Symfony-Benutzer für Moderator |

Client-Konvention: HTTPS verwenden und `Accept: application/json` senden. Antworten des Controllers sind JSON. Firewall, Proxy oder Fehlerbehandlung können davon abweichende Antworten, Weiterleitungen oder Statuscodes erzeugen.

## 4. Authentifizierung und Token-Lebenszyklus

### 4.1 Zwei getrennte Identitätsquellen

Der Controller verwendet sowohl Symfony-Authentifizierung als auch eine direkte Datenbanksuche nach `outlookPluginToken`. Ein Plugin-Token setzt durch diesen Controller allein keinen Symfony-Security-Benutzer.

Für `/login` und `/logout` muss `getUser()` einen passenden `App\Entity\User` liefern. Ein Token-Header wird dort nicht ausgewertet. Eine bestehende Web-Sitzung kann dies ermöglichen; ob und wie diese im Outlook-Kontext verfügbar ist, muss anhand der Anwendung geprüft werden.

Für `/server` wird nur der Tokenbenutzer innerhalb der Methode benötigt. Ob die Firewall zusätzlich eine Anmeldung verlangt, ist offen.

Für `/createConference` erfolgt die Serverberechtigungsprüfung mit dem Tokenbenutzer, die Moderatorzuweisung hingegen mit dem Symfony-Benutzer. Es gibt im Controller keinen Vergleich beider Identitäten. Ohne Symfony-Benutzer wird `null` an `setModerator()` übergeben; ob dies zulässig ist und welche Folgen es hat, hängt von Entity und weiteren Diensten ab.

**Integrationsentscheidung vor produktiver Raumerstellung:** Entweder serverseitig den validierten Tokenbenutzer als Moderator verwenden, oder nachweislich einen passenden Symfony-Security-Kontext herstellen und die Gleichheit der Identitäten sicherstellen. Der Client allein kann die fehlende serverseitige Gleichheitsprüfung nicht ersetzen.

### 4.2 Lebenszyklus

1. `/login` gibt ein bereits vorhandenes, truthy Token unverändert zurück.
2. Fehlt ein solches Token, wird `md5(uniqid($user->getUid(), true))` gespeichert und zurückgegeben.
3. Die gezeigte Erzeugung liefert einen MD5-Hexwert; der Client soll das Token trotzdem als undurchsichtige Zeichenfolge behandeln und keine feste Länge voraussetzen.
4. Im Controller ist keine Ablaufzeit, Refresh-Funktion, Gerätetrennung oder Tokenrotation bei erneutem Login implementiert. Externe Mechanismen sind unbekannt.
5. `/logout` setzt das Token des aktuellen Symfony-Benutzers auf `null` und speichert die Änderung, falls zuvor ein truthy Token vorhanden war.
6. Weil derselbe Benutzerwert wiederverwendet wird, betrifft ein Widerruf alle Clients, die diesen Tokenwert nutzen; eine Abmeldung nur eines Geräts ist hier nicht implementiert.

Workflow-Vorgabe: Token an die jeweilige Installation binden, nicht protokollieren und niemals in Outlook-Termintexte oder URLs übernehmen. Die konkrete Speicherung und Übergabe an das Plugin sind noch festzulegen.

## 5. Endpunkte

Alle Beispielwerte sind illustrativ. Die Typen der Entity-IDs und Namen müssen mit den Entity-Definitionen bestätigt werden; die JSON-Beispiele zeigen numerische IDs und Zeichenfolgen.

### 5.1 Token abrufen: `/login`

**Voraussetzung:** Authentifizierter Symfony-Benutzer. Keine Request-Parameter und keine Zugangsdaten im Body vorgesehen.

```http
POST /room/outlook/plugin/login HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
```

Der notwendige Security-Kontext ist im Beispiel nicht dargestellt; ohne ihn ist dies kein vollständiger ausführbarer Login-Aufruf.

Erfolg, HTTP 200:

```json
{
  "token": "0123456789abcdef0123456789abcdef",
  "name": "Erika Musterfrau"
}
```

| Feld | Bedeutung |
| --- | --- |
| `token` | Wiederverwendetes oder neu erzeugtes Plugin-Token |
| `name` | `getFirstName() + " " + getLastName()`; ohne explizites Trimmen |

Es gibt keine definierte JSON-Fehlerantwort für einen fehlenden Symfony-Benutzer. Die Methode prüft nicht auf `null`, bevor sie User-Methoden aufruft. Eine vorgeschaltete Firewall kann den Aufruf bereits vorher abweisen oder umleiten.

### 5.2 Token widerrufen: `/logout`

**Voraussetzung:** Authentifizierter Symfony-Benutzer. Keine Request-Parameter. Ein mitgesendetes Plugin-Token bestimmt hier nicht den abzumeldenden Benutzer.

```http
POST /room/outlook/plugin/logout HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
```

Erfolg nach Widerruf beziehungsweise bei bereits fehlendem Token, HTTP 200:

```json
{"token": null}
```

Technische Genauigkeit: Ein vorhandener anderer falsy Wert wie eine leere Zeichenfolge wird nicht normalisiert; die Methode würde diesen unverändert zurückgeben. Ob solche Werte vorkommen können, ist ohne Entity-/Datenkenntnis offen.

Der Endpunkt invalidiert im gezeigten Code keine Symfony-Sitzung und löscht keine Räume. Fehlende Authentifizierung hat keinen hier definierten JSON-Fehlervertrag.

### 5.3 Server auflisten: `/server`

```http
GET /room/outlook/plugin/server HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
Authorization: 0123456789abcdef0123456789abcdef
```

**Wichtig:** `Authorization: Bearer <token>` wird im gezeigten Controller nicht zerlegt. Der gesamte Headerinhalt wird als Suchwert verwendet.

Verarbeitung:

1. Benutzer mit `outlookPluginToken = Authorization-Header` suchen.
2. `getServersFromUser($user)` ausführen.
3. Je Server `id = getId()` und `name = getServerName()` zurückgeben.

Erfolg, HTTP 200:

```json
[
  {"id": 10, "name": "Konferenzserver Berlin"},
  {"id": 20, "name": "Konferenzserver Hamburg"}
]
```

Ein Benutzer ohne verfügbare Server erhält `[]`. Das ist ein erfolgreicher leerer Zustand, kein Anmeldefehler. Sortierung und Pagination sind nicht im Controller definiert.

Kein Benutzer zum übergebenen Suchwert gefunden, HTTP 200:

```json
{"error": true, "reason": "User not found"}
```

Der Header ist für den Client verpflichtend. Der Controller weist fehlende oder leere Werte jedoch nicht explizit zurück; siehe Abschnitt 8.

### 5.4 Konferenz erstellen: `/createConference`

```http
POST /room/outlook/plugin/createConference HTTP/1.1
Host: jitsi-admin.example.test
Accept: application/json
Content-Type: application/x-www-form-urlencoded
token: 0123456789abcdef0123456789abcdef

server_id=10
```

Dieser Request zeigt Token und Nutzdaten. Er garantiert wegen der offenen Moderator-/Security-Frage noch keine erfolgreiche Ausführung ohne zusätzlichen Symfony-Security-Kontext.

| Eingabe | Übertragung | Client-Anforderung |
| --- | --- | --- |
| Plugin-Token | Header `token` | Nicht leer; unverändert senden |
| `server_id` | Formularfeld | ID aus der zuletzt geladenen Serverliste, für den Transport in eine Zeichenfolge umwandeln |

Der Controller liest `server_id` mit `$request->get('server_id')`. Als Client-Konvention ein Formular senden; keine gleichnamigen Query-Parameter parallel mitsenden. JSON wie `{"server_id":10}` ist kein zugesicherter Request-Vertrag: Der Controller verwendet weder `toArray()` noch `getPayload()` zum Einlesen von JSON [S2].

Andere Nutzdaten wie Outlook-Betreff, Beginn, Ende, Zeitzone, Teilnehmer, Beschreibung oder Wiederholung werden von dieser Methode nicht ausgewertet.

Verarbeitung in dieser Reihenfolge:

1. Server anhand von `server_id` laden.
2. Benutzer anhand des Headers `token` laden.
3. Prüfen, ob der Server in `getServersFromUser($user)` enthalten ist. Der Code verwendet `in_array()` ohne Strict-Flag.
4. `createNewRoomFromName(md5(uniqid()), $server)` aufrufen.
5. Moderator auf `$this->getUser()` setzen; `public`, `totalOpenRooms` und `isFastConference` jeweils auf `true` setzen.
6. Raum persistieren und flushen.
7. URL über `own_room_startPage` mit `uid = $room->getUid()` generieren und an `CreateHttpsUrl` übergeben.
8. URL und `$room->getName()` als einzelnes Objekt in einem Array zurückgeben.

Die genaue Bedeutung der Raumflags und die Zugangsberechtigungen der Zielseite sind nicht durch diesen Controller allein dokumentiert.

Erfolg, HTTP 200; URL-Pfad und Titel sind hier ausdrücklich Beispielwerte:

```json
[
  {
    "url": "https://jitsi-admin.example.test/example-room-link",
    "title": "example-generated-room-name"
  }
]
```

Die tatsächliche URL-Struktur ist ohne Routendefinition und URL-Service unbekannt. Der Titel stammt aus dem erzeugten Raum, nicht aus einem gesendeten Outlook-Betreff. Die Antwort enthält keine separaten Felder für Raum-ID, UID, Moderatorlink, Teilnehmerlink oder Ablaufdatum.

Fachliche Fehler, jeweils HTTP 200:

| `reason` | Bedingung | Empfohlene Plugin-Reaktion |
| --- | --- | --- |
| `Server not found` | Kein Server zur übergebenen ID gefunden | Serverliste aktualisieren und neu auswählen lassen |
| `User not found` | Kein Benutzer zum übergebenen Tokenwert gefunden | Verbindung als ungültig markieren; erneute Verbindung anbieten |
| `Server not allowed for user` | Server nicht in der verfügbaren Serverliste | Liste aktualisieren; keine automatische Ersatzauswahl mit Raumerstellung |

Alle drei verwenden diese Objektform:

```json
{"error": true, "reason": "Server not found"}
```

Fehlt `server_id` oder hat der Wert einen ungeeigneten Typ, gibt es keine ausdrückliche Eingabevalidierung. Deshalb keine bestimmte Fehlerantwort für solche Eingaben zusichern; Doctrine oder Symfony können vorher eine Exception auslösen.

## 6. Antwortauswertung im Plugin

Workflow-Vorgabe für den API-Client:

1. Bei Netzwerkfehlern zwischen sicher nicht gestarteter Aktion und unklarem Ausgang unterscheiden, soweit die Laufzeit dies ermöglicht.
2. HTTP-Status prüfen. Nicht-2xx als Transport-/Authentifizierungs-/Serverfehler behandeln; keinen einheitlichen JSON-Body voraussetzen.
3. JSON-Antwort prüfen und parsen. HTML oder eine unerwartete Weiterleitung darf nicht als API-Erfolg gelten.
4. Ist der Body ein Objekt mit `error === true`, liegt ein fachlicher Fehler vor – auch bei HTTP 200.
5. Andernfalls die zum Endpunkt passende Erfolgsstruktur prüfen. Ein leerer Body oder eine abweichende Struktur ist kein Erfolg.
6. Erst nach erfolgreicher Validierung Plugin-Zustand und gegebenenfalls Outlook-Termin ändern.

| Endpunkt | Erwartete Erfolgsstruktur für den Client |
| --- | --- |
| `/login` | Objekt mit nicht leerem String `token` und String `name` |
| `/logout` | Objekt mit `token: null` im regulären Token-Lebenszyklus |
| `/server` | Array von Objekten mit `id` und `name`; leeres Array zulässig |
| `/createConference` | Array mit einem Objekt mit nicht leerer `url` und `title`; Feldtypen mit Entity-/Service-Vertrag bestätigen |

Workflow-Vorgabe: Zurückgegebene URLs als URLs validieren und beim Einfügen in HTML korrekt maskieren. Token und Cookies nicht in Logs aufnehmen. Den Namen nur zur Anzeige nutzen, nicht als stabile Benutzer-ID: Eine solche ID liefert `/login` nicht.

## 7. Abgeleitete Outlook-Workflows

Diese Abläufe sind Vorgaben für die spätere Umsetzung. Office-APIs, unterstützte Outlook-Clients und der Anmeldedialog sind nicht Bestandteil des vorliegenden Controllers und müssen gesondert festgelegt werden.

### A. Installation verbinden

1. Installationsadresse konfigurieren und dem Benutzer zur Prüfung anzeigen.
2. Einen von der Anwendung unterstützten Authentifizierungsablauf starten. Login-URL, Callback und Dialog-/Taskpane-Übergabe nicht erfinden.
3. Sobald ein verifizierter Symfony-Benutzerkontext verfügbar ist, `/login` aufrufen.
4. `token` und `name` aus der validierten Antwort übernehmen; Token der Installation zuordnen.
5. `/server` mit `Authorization: <token>` laden.
6. Serverauswahl anbieten. Bei leerer Liste einen leeren Zustand anzeigen und Raumerstellung deaktivieren.

Offen: Wie ein bereits angemeldeter Browserkontext ein Token sicher an das Outlook-Plugin übergibt. Der Controller liefert JSON, aber keine Callback-Seite und keinen Dialog-Nachrichtenkanal.

### B. Plugin erneut öffnen

1. Gespeicherte Installationsadresse und gegebenenfalls Token laden.
2. Ohne Token Verbindung anbieten.
3. Mit Token `/server` erneut laden, statt die alte Serverliste dauerhaft als gültig anzusehen.
4. Bei `User not found` Neuverbindung anbieten. Ein Netzwerkfehler allein belegt keine Token-Ungültigkeit.
5. Eine gespeicherte Serverauswahl nur wiederverwenden, wenn sie weiterhin in der Liste vorhanden ist.

### C. Konferenz in einen Outlook-Termin einfügen

Voraussetzungen: gültiges Token, ausgewählter Server, geeigneter editierbarer Outlook-Termin und geklärte Moderator-/Security-Frage.

1. Eine ausdrückliche Benutzeraktion startet die Erstellung. Während der Anfrage weitere Klicks blockieren.
2. `/createConference` mit dem Header `token` und Formularfeld `server_id` aufrufen.
3. Antwort gemäß Abschnitt 6 prüfen.
4. `url` und `title` zunächst im Plugin-Zustand sichern, damit ein Fehler beim anschließenden Einfügen keine erneute Raumerstellung erfordert.
5. Den erhaltenen Link in den Termin einfügen. Vorhandenen Termininhalt erhalten; Betreff und Ort nur nach festgelegter Produktentscheidung ändern.
6. Schlägt ausschließlich das Einfügen fehl, denselben Link erneut zum Einfügen oder Kopieren anbieten.
7. Wiederholtes Ausführen im selben Termin soll einen bereits gespeicherten Link wiederverwenden, sofern der Benutzer nicht ausdrücklich eine weitere Konferenz anlegen will.

Das Backend erstellt hier nur den Raum. Es speichert oder versendet keinen Outlook-Termin und lädt keine Outlook-Teilnehmer ein. Die sichere Speicherung der Raumzuordnung zum Termin ist eine noch zu implementierende Plugin-Funktion.

### D. Unklarer Ausgang einer Raumerstellung

Bei Timeout, Verbindungsabbruch, ungültiger Erfolgsantwort oder Serverfehler kann der Raum bereits gespeichert worden sein. Im Controller liegt `flush()` sogar vor der abschließenden URL-Erzeugung.

Workflow-Vorgabe: Kein automatischer Retry von `/createConference`. Einen unklaren Zustand anzeigen und eine bewusste Wiederholung anbieten, die einen weiteren Raum erzeugen kann. Ein Endpoint zum Wiederfinden eines Raums über eine Request-ID ist nicht vorhanden.

### E. Verbindung trennen

Zwei unterschiedliche Aktionen klar benennen:

- **Lokal trennen:** Lokales Token, Serverauswahl und Verbindungszustand entfernen. Dadurch ist das Token auf dem Server nicht widerrufen.
- **Token widerrufen:** `/logout` in einem verifizierten Symfony-Benutzerkontext aufrufen und nach erfolgreicher Antwort lokale Zugangsdaten entfernen. Dieser Kontext muss zum gewünschten Konto gehören; der Token-Header bestimmt das Konto nicht.

Scheitert der Widerruf oder fehlt der Security-Kontext, darf das Plugin nur die lokale Trennung bestätigen. Ein späterer automatischer `/login`-Aufruf würde bei weiterhin bestehender Web-Sitzung wieder ein Token ausstellen und sollte nicht unmittelbar auf eine bewusste Trennung folgen.

## 8. Vor der Integration zu klärende Backend-Punkte

| Punkt | Befund im Controller | Erforderliche Klärung oder Änderung |
| --- | --- | --- |
| Moderatoridentität | Berechtigung basiert auf Tokenbenutzer, Moderator auf `getUser()` | Tokenbenutzer als Moderator verwenden oder Identitäten serverseitig konsistent prüfen |
| Fehlende Tokens | Keine explizite Prüfung auf fehlende/leere Header | Vor der Datenbanksuche leere Werte ablehnen |
| Null-Suche | Ein fehlender Header wird als `null` an `findOneBy()` weitergereicht | Falls ein Benutzer mit Token `null` gefunden wird, kann ein Request ohne Token als dieser Benutzer behandelt werden; tatsächliche Erreichbarkeit hängt von Daten und Firewall ab |
| Anmeldung | `/login` setzt einen Security-Benutzer voraus | Security-Konfiguration, Login-Einstieg und sichere Tokenübergabe festlegen |
| Widerruf | `/logout` nutzt ausschließlich den Security-Benutzer | Kontozuordnung und Widerruf aus dem Plugin prüfen |
| Browserzugriff | Keine CORS- oder Cookie-Regeln im Ausschnitt | Erlaubte Origins, Header, Preflight und gegebenenfalls Credentials im Zielkontext prüfen; deren Funktion nicht voraussetzen |
| HTTP-Methoden/CSRF | Keine Methodeneinschränkungen oder CSRF-Prüfung im Controller sichtbar | Schreiboperationen serverseitig auf gewünschte Methoden begrenzen; vorhandenen CSRF-Schutz der Anwendung prüfen |
| Token-Erzeugung | `md5(uniqid(...))` | Sicherheitsanforderungen an Zugriffstokens prüfen; empfohlen ist eine kryptografisch sichere Zufallsquelle statt dieser Erzeugung |
| Eingabevalidierung | `server_id` und Token werden direkt weitergereicht | Typen, Pflichtfelder und einheitliche Fehler festlegen |
| URL-Ziel | Route `own_room_startPage` mit UID | Prüfen, ob die Zielseite für eingeladene Teilnehmer geeignet ist und welche Anmeldung sie verlangt |
| Wiederholung | Kein Idempotenzschlüssel oder Nachschlage-Endpunkt | Für zuverlässige Retries Backend-Vertrag erweitern; bis dahin im Plugin keine automatischen Create-Retries |

Diese Punkte sind keine bereits implementierten API-Funktionen. Sie dürfen in generiertem Plugin-Code nicht als gelöst vorausgesetzt werden.

## 9. Akzeptanzkriterien für die spätere Umsetzung

- Login übernimmt das zusätzliche Feld `name` und erfindet keinen Passwort-Body.
- Serverlisten verwenden `Authorization` ohne Bearer-Präfix; Konferenzerstellung verwendet `token`.
- Formularkodierung und das Feld `server_id` sind korrekt; Outlook-Titel oder Zeiten werden nicht als unterstützte Backend-Eingaben ausgegeben.
- Fachliche Fehler werden auch bei HTTP 200 erkannt; `[]` bei `/server` bleibt ein erfolgreicher leerer Zustand.
- Die Konferenzantwort wird als Array verarbeitet; die zurückgegebene URL wird nicht anhand älterer Routen wie `room_join` rekonstruiert.
- HTML-Anmeldeseiten, fehlendes JSON, unerwartete Strukturen und Transportfehler werden abgefangen.
- Leere Tokens werden clientseitig nicht versendet; dies ersetzt die nötige serverseitige Prüfung nicht.
- Raumerstellung ist bis zur Klärung der Moderatoridentität als Integrationsblocker gekennzeichnet.
- Doppelklicks und automatische Retries erzeugen nicht unbemerkt weitere Räume.
- Bei fehlgeschlagenem Outlook-Einfügen bleibt ein bereits empfangener Raumlink wiederverwendbar.
- Lokale Trennung und serverseitiger Widerruf werden getrennt dargestellt; ein fehlgeschlagener Widerruf wird nicht als erfolgreich bestätigt.
- Tests unterscheiden Controller-JSON-Fehler von vorgelagerten Security-/CORS-/Proxy-Fehlern. Die vollständige Anmeldung und der Browserzugriff benötigen Integrationstests in der Zielumgebung.

## 10. Arbeitsauftrag für Codex

> Verwende diese Dokumentation als Vertrag für den zuletzt bereitgestellten OutlookPluginController. Implementiere zunächst den API-Client und die Zustände für Verbindung, Serverauswahl, Konferenzerstellung, Einfügen und Trennung. Halte HTTP-Zugriffe, Authentifizierungsübergabe und Outlook-Integration getrennt. Übernimm exakt die dokumentierten Pfade, Header, Formularfelder und Antwortformen. Behandle Client-Konventionen als Implementierungsentscheidungen und offene Backend-Punkte als ungelöste Abhängigkeiten. Erfinde keine Login-, Refresh-, Callback-, Kalender- oder Raumverwaltungs-Endpunkte. Prüfe vor der produktiven Integration Security-Konfiguration, Moderatoridentität, leere Tokens, CORS und die Teilnehmer-Eignung der Ziel-URL. Implementiere ohne Backend-Erweiterung keinen automatischen Retry für die Raumerstellung. Ergänze Tests für die dokumentierten Erfolgs-, Fehler- und Wiederherstellungsfälle.

## 11. Quellen

- **Primärquelle:** Vollständiger PHP-Controller aus der Nutzernachricht vom 20. Oktober 2026. Für Request-Felder, Header, Antwortformen und Kontrollfluss ist diese Fassung maßgeblich; frühere Fassungen im Gespräch weichen ab.
- **[S1] Symfony Routing:** [Matching HTTP Methods](https://symfony.com/doc/current/routing.html#matching-http-methods), abgerufen am 20. Oktober 2026. Belegt das Framework-Standardverhalten bei fehlender Methodeneinschränkung; die installierte Projektversion ist unbekannt.
- **[S2] Symfony HttpFoundation:** [The HttpFoundation Component](https://symfony.com/doc/current/components/http_foundation.html), abgerufen am 20. Oktober 2026. Dokumentiert Formular-/Requestdaten sowie das explizite Einlesen von JSON mittels `toArray()` beziehungsweise `getPayload()`.

Verlässlichkeit: Der beschriebene Kontrollfluss ist direkt am gelieferten Code nachvollziehbar. Das produktive Zusammenspiel mit Symfony-Security, Services, Datenbank und Outlook ist nicht verifiziert.
