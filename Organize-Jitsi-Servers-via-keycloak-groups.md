# Manage Jitsi Servers with keycloak groups

## Set up Jitsi-admin and Keycloak
### Add a new group in Keycloak

you need at least a group to connect servers to

you need a group for admins which are alloed to creat new servers on the jitsi-admin

![new Group](https://user-images.githubusercontent.com/22790152/111772206-e56fe480-88ac-11eb-872e-8141337d95a8.png)

### Create new group mapper
![Create group mapper](https://user-images.githubusercontent.com/22790152/111772204-e4d74e00-88ac-11eb-948f-e1d6e5db51a7.png)

Add now Users to the group which you just have created


### select if you want to allow that all users can create new server or only the admins
set in the env.local:
laf_CreateServerOpenToEveryone=0
### select which keycloak group a user needs to create a new server. This mostly is called admin.
laf_keycloakGroupToCreateServer=/admin
### set an email adress which user can see if they are not alled to setup a new server.
laf_administratorEmail=myAdmin@localhost.de

## Connect usergroup with a server
### select the serverId for the server you want to connect with a keycloak group
The ServerId you can find in the database or when you hover over the server setting in the url

start up a console in the jitsi-admin director and type:
`php bin/console app:connectServerAndGroups <serverId> <keycloakGroup>`


a keycloakgroup looks like this: __/all__

if you use windows, you need to put an leading slash infront of the group so it looks like this :__//all__

### remove ServerId from a keycloakgroup
The ServerId you can find in the database or when you hover over the server setting in the url

start up a console in the jitsi-admin director and type:
`php bin/console app:removeServerAndGroups <serverId> <keycloakGroup>`


a keycloakgroup looks like this: __/all__

if you use windows, you need to put an leading slash infront of the group so it looks like this :__//all__

## Result
all users which are in the keycloakgroup can now create rooms in the server which is attached via the keycloak group
