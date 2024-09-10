# Manage Jitsi Servers with keycloak groups

## Set up Jitsi-admin and Keycloak
### Add a new group in Keycloak

you need at least a group to connect servers to

you need a group for admins which are alloed to creat new servers on the jitsi-admin
![image](https://github.com/user-attachments/assets/2b4f1105-9d0a-48e1-8865-3ce5591dbf86)

Add now add Users to the group which you just have created. By selecting the group and then add the users in the tab members

### Create new group mapper

![image](https://github.com/user-attachments/assets/c5fa6d3c-f3da-4e2d-872e-69727f6619d0)
![image](https://github.com/user-attachments/assets/b140cee4-fcfd-4787-a230-c48d049192a5)
![image](https://github.com/user-attachments/assets/2b14ed9c-de70-4e24-b6e2-d8ec00be73cc)
![image](https://github.com/user-attachments/assets/8c55c1d1-82d6-465b-b054-4431582c794f)
![image](https://github.com/user-attachments/assets/ef0b216f-62a0-44c2-b28e-192c19050d71)
![image](https://github.com/user-attachments/assets/f044f3db-4b4c-4c7c-9520-72a76ac8482b)



### select if you want to allow that all users can create new server or only the admins
set in the env.local:
laf_CreateServerOpenToEveryone=0
### select which keycloak group a user needs to create a new server. This mostly is called admin.
laf_keycloakGroupToCreateServer=/admin
### set an email adress which user can see if they are not alled to setup a new server.
laf_administratorEmail=myAdmin@localhost.de

## Connect usergroup with a server
in the GUI after creating a server you can add in the extra options keycloak groups or email domains which are allowed to use the server.


a keycloakgroup looks like this: __/all__

if you use windows, you need to put an leading slash infront of the group so it looks like this :__//all__

### remove ServerId from a keycloakgroup
You can remove a keycloakgroup or domain which is allowed to use the server directly from the GUI by pressing the trash


a keycloakgroup looks like this: __/all__

if you use windows, you need to put an leading slash infront of the group so it looks like this :__//all__

## Result
all users which are in the keycloakgroup can now create rooms in the server which is attached via the keycloak group
