Für den Jitsi Admin wird eine Standard VirtualHost Config im Apache benötigt.

In Symofny ist es möglich env.local Variablen über den Apache Server bereit zustellen. Dafür haben wir uns hier nicht entschieden, sondern alle Variablen in einer eigene env.local beschrieben.

Die wichtigen Teile in dieser Konfiguration sind die Option FollowSymLinks und der Modus mod_rewrite in Apache. mod_rewrite ist notwendig um die URL von den Standard php Routen auf normale URLs umzuschreiben. Ohne mod_rewrite und FollowSymLink wird der ODC nicht korrekt funktionieren

        <VirtualHost *:443>

        ServerAdmin info@example.de
        DocumentRoot /var/www/jitsi-admin/public/

        <Directory /var/www/jitsi-admin/public>
        Options FollowSymLinks
        AllowOverride All
        Order Allow,Deny
        Allow from All
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        ServerName example.de
        ServerAlias www.example.de
        </VirtualHost>