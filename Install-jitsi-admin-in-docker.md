
![jitsi-admin-docker](https://user-images.githubusercontent.com/22790152/162160800-3d124b37-f3e8-4d9a-9325-2a99cc3cf7d4.png)


# Jitsi Admin in Docker

[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-v2.0%20adopted-ff69b4.svg)](code_of_conduct.md)
[![Crowdin](https://badges.crowdin.net/jitsi-admin/localized.svg)](https://crowdin.com/project/jitsi-admin)

Jitsi-Admin is now available as docker installation
## Why?
the jitsi-admin is getting bigger and bigger.
first we started just with an apache server. Then the keycloak came to make authentification easier. BUt the installation getting harder and harder.

Now we added mercure rocks hub to enable real time communication.
This all leads to a bigger complexity. To make the installation as easy as before, we created a new docker installer.

### Jitsi admin main application docker image
#### Main jitsi admin appplication
https://hub.docker.com/r/h2invent/jitsi-admin-main
#### Jitsi admin websocket application docker image
https://hub.docker.com/r/h2invent/jitsi-admin-websocket

### Installation
Clone this repo in your directory.
We suggest to clone it into a persistant directory.

```
cd ~
git clone https://github.com/H2-invent/jitsi-admin.git
cd jitsi-admin
```
From here you can decide if you want to use the jitsi-admin only for local testing or if you want to run it with a real Domain.

**Important: The installation is not production ready. So you have to apply your own security rules**.

#### Install local Jitsi-admin
##### Prerequisites
* unused port 80
* Docker and docker compose installed
  * Docker for Ubuntu: https://docs.docker.com/engine/install/ubuntu/
  * Docker for Debian: https://docs.docker.com/engine/install/debian/
* sed installed
* Debian 10 or comparable
* Docker engine version > 19.03.0 [Docker Version check](https://docs.docker.com/compose/compose-file/compose-versioning/#compatibility-matrix)
* Tested with docker-compose version 2.4 and 2.7 
```
sudo wget https://github.com/docker/compose/releases/download/v2.7.0/docker-compose-linux-x86_64 -O /usr/local/bin/docker-compose
sudo chmod +x  /usr/local/bin/docker-compose
docker-compose -v
```

start the installer with 
`sudo bash installDocker.sh`
Now you are going to be asked for a lot informations.

![installDocker](https://user-images.githubusercontent.com/22790152/162160897-4f08a419-3770-4f0b-b15a-bfcd3eb76da4.PNG)


* Enter here **dev** and **http**
* Then enter the local url you want to use to enter the application.
* Enter you SMTP credentials

Hit enter and wait. After some minutes just go to the browser and enter **http://<yourDomain>** and your jitsi-admin is up.

### Install with Letsencrypt
##### Prerequisites
* unused port 80 **and** 443
* Docker and docker compose installed
* sed installed
* Debian 10 or comparable

start the installer with
`bash installDocker.sh`
Now you are going to be asked for a lot informations.

![installDockerProd](https://user-images.githubusercontent.com/22790152/162160930-7b6a95f1-a0ab-4993-a604-c774f5c4d7ee.PNG)


* Enter here **prod** and **https**
* Then enter the  url you want to use to enter the application.
* Enter you SMTP credentials

Hin enter and wait. 
After some minutes just go to the browser and enter **https://yourDomain.com** and your jitsi-admin is up.

### I want to harden my keycloak

The keycloak is accessible from the domain: http/s://keycloak.<yourDomain>. 
Just klick on Admin console and then the username: **admin** and the password is saved in the file **docker.conf** in the Parameter: **KEYCLOAK_ADMIN_PW**
Here you can now set up you keycloak as wished.


### I want to see the traefik Services:
Go to http/s://traefik.yourDomain.com

## Restriction
* Behind a reverse proxy please make sure you redirect all requests correcly to the jitsi-admin installation. TLS-Encyrption mybe a little bit difficult but it is in your hand if the reverse proxy or the jitsi-admin is the TLS Endpoint.


## Troubleshoooting

Installation throws 500 error after instaling jitsi-admin in docker
__This deletes all volumes and all stored data!!__
```
docker-compose down -v
git add .
git stash
bash installDocker.sh
```
