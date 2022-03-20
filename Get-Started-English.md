## 1. Download or Git Clone
Download the documents as a .ZIP archive to your local PC or directly to the server via SSH using Git Clone.

Unzip the ZIP archive to the desired location and continue the installation via the server (SSH) console.

All SRC and template files are included in this archive. The database must be created and set up separately later.

## 2. create database
Create an empty mySQL database. The mySQL user must have all rights for this database. The mySQL user must be entered in the .env.local.

## 3. Create .env.local
Create an empty .env.local file in the root directory of Jitsi Admin and copy the text with your customizations into it.

A keycloak server must be entered in the ENV. For this, a new client must also be created on the Keycloak.

[For example the .env.local from the Master Branch](https://github.com/H2-invent/jitsi-admin/blob/master/.env.sample)

### 3.1 Apache configuration
For the Apache server a VirtualHost Config is still needed.

Symfony needs the **FollowSymLinks** option and **mod_rewrite** enabled. Basically, **SSL encryption** is also recommended.

[Apache2 VirtualHost Config](https://github.com/H2-invent/jitsi-admin/wiki/Apache-Config)

**At least PHP 7.4 is needed**

For a propper installation you need the following php-extensions:

- php7.4
- php7.4-mbstring
- php7.4-xsl
- php7.4-dom
- php7.4-xml
- php7.4-gd
- php7.4-zip
- php7.4-intl
- php7.4-curl
- php7.4-mysql
- libapache2-mod-php7.4
- php7.4-ldap

To generate the JS and CSS files the Jitsi-admin uses nodeJs

- npm
- nodejs

To install the dependencies we deliver the Jitsi-Admin already with a composer.phar

### 3.2 Install mercure hub to enable realtime commnication
install Mercure-hub to get realtime communication between the clients and the server
 [Install Mercure hub](https://github.com/H2-invent/jitsi-admin/wiki/Install-Mercure-hub-for-realtime-communication-(SSE)----This-is-necessary-for-the-new-lobby-function)

## 4. install vendor files with composer
In the next step you have to install all vendor files using composer

To do this, run the command in the SSH console.
````
php composer.phar install
````

## 5. initiate database
Create the database schema via the SSH console using one of the following commands.

To do this, run the command in the SSH console on the server. If the mySQL data is correctly created in the .env.local the database schema will be created.
````
php bin/console doctrine:schema:create
php bin/console doctrine:schema:update --force
php bin/console doctrine:mig:mig  --> this will lead to an error but it is okay
php bin/console doctrine:migrations:version --add --all
````

## 6. NPM install and NPM run build
All static JavaScript documents are downloaded afterwards and processed with WebPack. NodeJS is therefore required on the server to build the CSS and JS data. The first run of npm install can take a long time and load the server to 100%.
````
npm install
npm run build
````

## 7. start setup pipeline
After the setup is complete, run the pipeline to create missing folders and adjust permissions. It is important that the cache and log folders have the correct permissions of the Apache user, because Symfony has to write to these folders.
````
bash BranchPipeline.sh
````
## 9. Create Cron jobs
some tasks have to done in regular intervalls. To enable the cronjob add thi command to you ctrontab:
`* * * * * /var/www/jitsi-admin/bin/console cron:run 1>> /dev/null 2>&1`
After this add the following cronjobs to the application by change to the app directory (/var/www/jitsi-admin) and enter the following command:
`php bin/console cron:create`
Here the following tasks have to be added:
```
sendReminder
app:cron:sendReminder
*/10 * * * *
Send the notification 
```
```
cleanCron
cron:reports:truncate 30
0 */1 * * *
delete old reports after 30 days
```
```
IndexUser
app:index:user
0 */1 * * *
reindex users
```
```
CleanupLobby
app:lobby:cleanUp 2
*/10 *  *  *  *
delete old lobby users after 2 hours
```


## 8. server hardening
It is up to the operator's discretion to protect the server against hacking.

Use server to run in a private cloud and keep the attack vectors as low as possible. Deploy server firewall and nginx load ballancer for better availability. Install auditd on the servers to keep track of possible configuration changes. Use Fail2Ban for more controlled SSH access on the servers Configure ssh key based SSH access.

## 9. Create Cron jobs
some tasks have to done in regular intervalls. To enable the cronjob add thi command to you ctrontab:
`* * * * * /var/www/jitsi-admin/bin/console cron:run 1>> /dev/null 2>&1`
After this add the following cronjobs to the application by change to the app directory (/var/www/jitsi-admin) and enter the following command:
`php bin/console cron:create`
Here the following tasks have to be added:
```
sendReminder
app:cron:sendReminder
*/10 * * * *
Send the notification 
```
```
cleanCron
cron:reports:truncate 30
0 */1 * * *
delete old reports after 30 days
```
```
IndexUser
app:index:user
0 */1 * * *
reindex users
```
```
CleanupLobby
app:lobby:cleanUp 2
*/10 *  *  *  *
delete old lobby users after 2 hours

## 10. Setup your first jitsi meeting
[Visit this page](https://h2-invent.com/post/howtos/jitsi-meeting-erstellen)