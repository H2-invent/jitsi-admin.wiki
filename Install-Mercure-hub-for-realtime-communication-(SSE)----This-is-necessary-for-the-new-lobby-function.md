First the mercure hub has to be downloaded and installed as described.
Fot this, follow the instruction on the mercure rocks page:
https://mercure.rocks/docs/hub/install
You get the latest binary from here:
https://github.com/dunglas/mercure/releases
We recommend to crate a systemd file to restart the mercure service automaticals on server restart.

normaly the mercure hib listen on tpc:3000 port for the clients to connect to. To prevent to many open porty on the server, here it is necessary to forward a request to the apache webserver to the mercure-hub.

for this we activate the apache reverse proxy module:

`a2enmod proxy`
and 
`a2enmod http_proxy`
and
`a2enmod proxy_balance`

to setup the reverse route the following part has to be added in you apache config file:
```
<VirtualHost *:443>
.......
here comes the normal jitsi-admin config
</VirtualHost>

ProxyPass /.well-known  http://127.0.0.1:3000/.well-known/mercure
ProxyPassReverse /.well-known http://127.0.0.1:3000/.well-known/mercure
ProxyPass /healthz http://127.0.0.1:3000/healthz
ProxyPassReverse /healthz  http://127.0.0.1:3000/healthz
```
After this the mercure hub is recieving http-requests via the apache reverse proxy.
to check the mercure is working and the apache is configured correctly, go to 
`http(s)://<serverUrl>/healthz`
there mus be a white page shown and no 404 error from the jitsi-admin.

Add the jitsi-admin url in your local .env.local file:
`MERCURE_URL=<here goes your domain>/.well-known/mercure`
