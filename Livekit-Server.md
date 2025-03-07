# Start the server in dev mode

You can start LiveKit in development mode by running: [Livekit in development](https://docs.livekit.io/home/self-hosting/local/#start-the-server-in-dev-mode)

# Deploy to a VM
This guide helps you to set up a production-ready LiveKit server on a cloud virtual machine.

This configuration utilizes Docker Compose and Caddy. Your LiveKit server will support a broad spectrum of connectivity options, including those behind VPN and firewalls (via TURN/TLS)

You do not need separate SSL certificates for this set up, we will provision them automatically with Caddy. (by using Let's Encrypt or ZeroSSL)

If desired, the generator can also assist with setting up LiveKit [Ingress](https://docs.livekit.io/home/ingress/overview/) and [Egress](https://docs.livekit.io/home/egress/overview/). This gives you the ability to ingest media from other sources, as well as enabling recording capabilities.

The Livekit Configuration can be found on there documentation: [Livekit Configuration Container](https://docs.livekit.io/home/self-hosting/vm/)

# Deploy to a Server with Systemd Service

## Install Redis Server and caddy
```
apt update && apt upgrade -y
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl lsb-release gpg

curl -fsSL https://packages.redis.io/gpg | gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/redis.list

curl -fsSL https://dl.cloudsmith.io/public/caddy/stable/gpg.key | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -fsSL https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt | tee /etc/apt/sources.list.d/caddy-stable.list

apt-get update
apt-get install -y redis
apt-get install -y caddy
```

## Setup caddy reverse proxy for Livekit
Add following caddy configuration to enable reverse proxy and ssl creation. The systemd configuration must be placed into **/etc/systemd/system/caddy-server.service**
```
[Unit]
Description=Livekit-Server by H2 invent
After=syslog.target network.target

[Service]
Type=simple
User=root
Group=root
ExecStart=caddy reverse-proxy --to 127.0.0.1:7880
Restart=always

[Install]
WantedBy=multi-user.target
```

After adding the Systemd Service Configuration, reload Systemctl and Start Livekit Server
```
systemctl daemon-reload && systemctl start caddy-server
```

## Setup Livekit User
```
useradd -r livekit -d /opt/livekit
```

## Download the Binary from Github
Download the binary, which can be found on the Github Repository of Livekit
```
cd /tmp/
wget https://github.com/livekit/livekit/releases/download/v1.8.4/livekit_1.8.4_linux_amd64.tar.gz
tar -zvxf livekit_1.8.4_linux_amd64.tar.gz
cp livekit-server /opt/livekit/
chown -R livekit /opt/livekit/
chmod +x /opt/livekit/livekit-server
```

## Systemd Service and Livekit Config
Create following systemd service configuration for livekit server in **/etc/systemd/system/livekit-rtc.service**
```ini
[Unit]
Description=Livekit-Server by H2 invent
After=syslog.target network.target

[Service]
Type=simple
User=livekit
WorkingDirectory=/opt/livekit/
ExecStart=/opt/livekit/livekit-server --bind 0.0.0.0 --config /opt/livekit/live-config.yaml
Restart=always
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

Create following Config for Livekit in /opt/livekit/livekit-config.yaml
```yaml
port: 7880

redis:
  address: 127.0.0.1:6379

rtc:
  tcp_port: 7881
  use_external_ip: true
  udp_port: 7882-7892

```

After adding the Systemd Service Configuration, reload Systemctl and Start Livekit Server
```
systemctl daemon-reload && systemctl start livekit-rtc
```
