Auf Grund der Composer Abhängigkeiten wird ein Webspace für den Betrieb der Webanwendung nicht empfohlen. Enterprise bedeutet, dass der Jitsi Admin als Manadatenlösung und interne Webanwendung betrieben werden kann. Die Verwaltung, Updates und Wartung muss durch die Zuständige und Verantwortliche Person durchgeführt werden.

**Mindestanforderungen an den Server:**
* 2 GB RAM
* 1 v-CDU
* 30 GB SSH Festplatte
* SSH Zugriff
* SSL Zertifikat
* Apache Server
* MySQL Server
* NodeJS 12.X und NPM für npm install und npm run build
* OAuth2 Server (Ab Version 2.X)

Für den Jitsi Admin wird ein OAuth Provider benötigt. Daher sind wir mit dem Jitsi Admin auf Keycloak umgezogen. Wir empfehlen daher auch einen Umzug auf einen Keycloak Server.