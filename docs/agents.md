# Pibble Homelab description

Primary function of the server is to host media and run multiple services are the following:
- AdGuard Home
- Navidrome
- Jellyfin
    - Sonarr
    - Radarr
    - Prowlarr
    - Flaresolverr
    - Lidarr
- QBittorrent
- Uptime Kuma
- Caddy for reverse proxies on the local network 

AdGuard is serving ips for the local home network via ipv4 connections only, ipv6 connections are still able to eb created through the router because of simplicity sake when setting up adguard home

# Information regarding the server OS and hardware
The server is running a ubuntu server 24.0.4 distribution, assume clients sshing into the server are either arch based distros or windows, either assumption is fine but always ask for clarification at the beginning of conversations. 

The hardware is a repurposed laptop with a broken screen which means I don't care about installing operating systems that would require an actual screen to be used and would rather have a bare metal distro installed for sshing into only. This parameter is here so suggestions will not recommend OS that place an emphasis on easier GUI interface for homelabs in the scenario in which I the user would like to switch. 

Important notes regarding hardware: 
- Decent to good tier CPU 
- 16gb of ram 
- 512 GB SSD primary for the homelab with docker and other important things running
- 8tb external HDD for jellyfin and other services to store media and films and other torrents

 
