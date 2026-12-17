# pibble-homelab

## Important notes

Change the docker images from latest to a set version to avoid it breaking when a new one comes out
## Current access
SSH:
ssh pibble@CURRENT_IP

## Planned services
- Jellyfin: port 8096
- Navidrome: port 4533
- AdGuard Home: later, after Ethernet/static IP
- Samba: later, after media drive
- Tailscale: later

## Storage plan
Internal SSD:
- Ubuntu Server
- Docker
- app configs
- service metadata

External 4TB HDD:
- music
- shows
- movies

## Important paths
/srv/homelab/docker-compose.yml
/srv/homelab/appdata
/srv/homelab/media
/srv/homelab/scripts
