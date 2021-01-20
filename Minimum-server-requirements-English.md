Due to Composer dependencies, a web space is not recommended for running the web application. Enterprise means that the Jitsi Admin can be operated as a manadata solution and internal web application. Administration, updates and maintenance must be performed by the person responsible and in charge.

**Minimum server requirements:**
* 2 GB RAM
* 1 v-CDU
* 30 GB SSH hard disk
* SSH access
* SSL certificate
* Apache Server
* MySQL Server
* NodeJS 12.X and NPM for npm install and npm run build
* OAuth2 server (from version 2.X)

For the Jitsi Admin an OAuth provider is required. Therefore, we have moved to Keycloak with the Jitsi Admin. We therefore also recommend moving to a Keycloak server.