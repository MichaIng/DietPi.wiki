### DietPi TCP/UDP port usage list

The following list gives the port numbers which are allocated by the software packages installed via the `DietPi-Software` installer.

| Port  | Software package | ID | TCP | UDP |
|-------|------------------|----|:---:|:---:|
| 21 | ProFTPD | `proftpd` | x | |
| 21 | vsftpd | `vsftpd` | x | |
| 22 | Dropbear | `dropbear` | x | |
| 22 | OpenSSH | `opensshserver` | x | |
| 53 | Tor Hotspot | `torhotspot` | | x |
| 53 | Pi-hole | `pihole` | | x |
| 53 | AdGuard Home | `adguardhome` | | x |
| 53 | Unbound | `unbound` | | x |
| 67 | WiFi Hotspot | `wifihotspot` | | x |
| 80 | Apache | `apache` | x | |
| 80 | Nginx | `nginx` | x | |
| 80 | Lighttpd | `lighttpd` | x | |
| 80 | HAProxy | `haproxy` | x | |
| 80 | FuguHub | `fuguhub` | x | |
| 80 | Tor Relay (obfs4 port) | `torrelay` | x | |
| 137 | Samba Server | `sambaserver` | | x |
| 138 | Samba Server | `sambaserver` | | x |
| 139 | Samba Server | `sambaserver` | x | |
| 443 | Certbot | `certbot` | x | |
| 443 | FuguHub | `fuguhub` | x | |
| 443 | Tor Relay (ORPort) | `torrelay` | x | |
| 445 | Samba Server | `sambaserver` | x | |
| 631 | CUPS | `cups` | x | |
| 1090 | ADS-B Feeder | `adsbfeeder` | x | |
| 1091 | ADS-B Feeder | `adsbfeeder` | x | |
| 1092 | ADS-B Feeder | `adsbfeeder` | x | |
| 1093 | ADS-B Feeder | `adsbfeeder` | x | |
| 1094 | ADS-B Feeder | `adsbfeeder` | x | |
| 1099 | ADS-B Feeder | `adsbfeeder` | x | |
| 1194 | OpenVPN | `openvpn` | | x |
| 1333 | myMPD | `mympd` | x | |
| 1337 | ympd | `ympd` | x | |
| 1338 | HAProxy | `haproxy` | x | |
| 1339 | Cuberite | `cuberite` | x | |
| 1340 | qBittorrent | `qbittorrent` | x | |
| 1704 | Snapcast Server | `snapcastserver` | x | |
| 1780 | Snapcast Server | `snapcastserver` | x | |
| 1880 | Node-RED | `nodered` | x | |
| 1883 | Mosquitto | `mosquitto` | x | |
| 2036 | Kavita | `kavita` | x | |
| 2037 | Komga | `komga` | x | |
| 2038 | Ubooquity | `ubooquity` | x | |
| 2039 | Ubooquity | `ubooquity` | x | |
| 2049 | NFS | `nfsserver` | x | |
| 2283 | Immich | `immich` | x | |
| 3000 | Gogs | `gogs` | x | x |
| 3000 | Gitea | `gitea` | x | x |
| 3000 | Forgejo | `forgejo` | x | x |
| 3001 | Grafana | `grafana` | x | |
| 3002 | Uptime Kuma | `uptimekuma` | x | |
| 3003 | Immich Machine Learning | `immichml` | x | |
| 3004 | Yovomi | `yuvomi` | x | |
| 3306 | MariaDB | `mariadb` | x | |
| 3389 | XRDP | `xrdp` | x | |
| 3478 | Nextcloud Talk (Coturn) | `nextcloudtalk` | x | x |
| 4000 | NoMachine | `nomachine` | x | |
| 4002 | SolidPing | 'solidping' | x | |
| 4533 | Navidrome | `navidrome` | x | |
| 5000 | Shairport Sync | `shairportsync` | x | |
| 5001 | OctoPrint | `octoprint` | x | |
| 5003 | IPFS Node | `kubo` | x | |
| 5252 | DietPi-Dashboard | `dietpidashboard` | x | |
| 5253 | DietPi-Dashboard | `dietpidashboard` | x | |
| 5299 | LazyLibrarian | `lazylibrarian` | x | |
| 5335 | Unbound | `unbound` | | x |
| 5353 | Avahi-Daemon | `avahidaemon` | | x |
| 5353 | Spotifyd | `spotifyd` | | x |
| 5901 | TigerVNC Server | `tigervncserver` | x | |
| 5980 | Remote.It | `remoteit` | | x |
| 6379 | Redis | `redis` | x | |
| 6600 | MPD | `mpd` | x | |
| 6667 | soju | `soju` | x | |
| 6680 | Mopidy | `mopidy` | x | |
| 6767 | Bazarr | `bazarr` | x | |
| 6789 | NZBGet | `nzbget` | x | |
| 6800 | Aria2 | `aria2` | x | |
| 6881 | qBittorrent | `qbittorrent` | x | |
| 6881 | rTorrent | `rtorrent` | x | |
| 6882 | Deluge | `deluge` | x | |
| 7000 | frp | `frp` | x | |
| 7396 | Folding@Home | `foldingathome` | x | |
| 7400 | frp | `frp` | x | |
| 7500 | frp | `frp` | x | |
| 7575 | VirtualHere | `virtualhere` | x | |
| 7745 | HomeBox | `homebox` | x | |
| 7878 | Radarr | `radarr` | x | |
| 8000 | Icecast | `icecast` | x | |
| 8001 | vaultwarden | `vaultwarden` | x | |
| 8002 | WebIOPi | `webiopi` | x | |
| 8003 | Koel | `koel` | x | |
| 8008 | Synapse | `synapse` | x | |
| 8010 | Paperless-ngx | `paperlessngx` | x | |
| 8080 | SABnzbd | `sabnzbd` | x | |
| 8080 | Airsonic-Advanced | `airsonic` | x | |
| 8080 | Tomcat | -- | x | |
| 8081 | Medusa | `medusa` | x | |
| 8082 | mjpg-streamer | `mjpgstreamer` | x | |
| 8083 | AdGuard Home | `adguardhome` | x | |
| 8084 | File Browser | `filebrowser` | x | |
| 8085 | HTPC Manager | `htpcmanager` | x | |
| 8086 | InfluxDB (DB) | `influxdb` | x | |
| 8087 | IPFS Node | `kubo` | x | |
| 8088 | InfluxDB (RPC) | `influxdb` | x | |
| 8089 | Pi-hole | `pihole` | x | |
| 8090 | YaCy | `yacy` | x | |
| 8091 | WhoDB | `whodb` | x | |
| 8096 | Emby | `emby` | x | |
| 8097 | Jellyfin | `jellyfin` | x | |
| 8112 | Deluge | `deluge` | x | |
| 8123 | Home Assistant | `homeassistant` | x | |
| 8124 | Domoticz (until DietPi v9.16) | `domoticz` | x | |
| 8127 | BirdNET-Go | `birdnetgo` | x | |
| 8181 | Tautulli | `tautulli` | x | |
| 8200 | ReadyMedia | `readymedia` | x | |
| 8384 | Syncthing | `syncthing` | x | |
| 8424 | Domoticz | `domoticz` | x | |
| 8443 | MineOS | `mineos` | x | |
| 8444 | openHAB | `openhab` | x | |
| 8489 | Pi-hole | `pihole` | x | |
| 8581 | Homebridge | `homebridge` | x | |
| 8686 | Lidarr | `lidarr` | x | |
| 8754 | ADS-B Feeder | `adsbfeeder` | x | |
| 8765 | motionEye | `motioneye` | x | |
| 8787 | Readarr | `readarr` | x | |
| 8888 | RPi-Monitor | `rpimonitor` | x | |
| 8989 | Sonarr | `sonarr` | x | |
| 9000 | Lyrion Music Server | `lms` | x | |
| 9001 | MinIO | `minio` | x | |
| 9002 | Portainer | `portainer` | x | |
| 9003 | Roon Bridge | `roonbridge` | | x |
| 9004 | MinIO | `minio` | x | |
| 9040 | Tor Hotspot | `torhotspot` | x | |
| 9051 | Tor Relay | `torrelay` | x | |
| 9090 | Prometheus | `prometheus` | x | |
| 9091 | Transmission | `transmission` | x | |
| 9100 | Prometheus Node Exporter | `prometheusexporter` | x | |
| 9117 | Jackett | `jackett` | x | |
| 9200 | ownCloud Infinite Scale | `ocis` | x | |
| 9442 | Portainer | `portainer` | x | |
| 9443 | Blynk Server | `blynkserver` | x | |
| 9696 | Prowlarr | `prowlarr` | x | |
| 9993 | ZeroTier | `zerotier` | x | |
| 9999 | ADS-B Feeder (first start only) | `adsbfeeder` | x | |
| 10000 | Webmin | `webmin` | x | |
| 10081 | Scrypted | `scrypted` | x | |
| 10443 | Scrypted | `scrypted` | x | |
| 11080 | Scrypted | `scrypted` | x | |
| 19132 | Nukkit | `nukkit` | | x |
| 19999 | Netdata | `netdata` | x | |
| 21115 | RustDesk Server | `rustdeskserver` | x | |
| 21116 | RustDesk Server | `rustdeskserver` | x | x |
| 21117 | RustDesk Server | `rustdeskserver` | x | |
| 21118 | RustDesk Server | `rustdeskserver` | x | |
| 21119 | RustDesk Server | `rustdeskserver` | x | |
| 25565 | PaperMC | `papermc` | x | |
| 25575 | PaperMC | `papermc` | x | |
| 30053 | ADS-B Feeder | `adsbfeeder` | x | |
| 32400 | Plex Media Server | `plex` | x | |
| 43210 | NAA Daemon | `naadaemon` | x | x |
| 49164 | rTorrent | `rtorrent` | x | |
| 51413 | Transmission | `transmission` | x | x |
| 55414 | UrBackup | `urbackupserver` | x | |
| 58846 | Deluge | `deluge` | x | |
| 64738 | Mumble Server | `mumbleserver` | x | |