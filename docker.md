# Docker

## Installing Docker Engine 

To install Docker Engine on Debian refer to [Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/) on https://docs.docker.com/.

## Start Docker at boot

On Linux (including Raspberry Pi OS), enable the Docker service so the daemon starts at every boot:

```bash
sudo systemctl enable docker
```

## Start containers automatically

To start existing containers automatically after a reboot, set the `unless-stopped` restart policy on them:

```bash
docker update --restart unless-stopped <container name or id>
```

