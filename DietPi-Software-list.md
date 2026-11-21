### DietPi-Software list
#### Collect useful information for developers
- **ID**: DietPi-Software internal ID (lower case software name without special characters), which can be used for automated install: `dietpi-software install <id>`. Some IDs differ from the plain name (`airsonic`, `foldingathome`, `immichml`, `lms`, `ocis`, `plex`, `sfpg`). The full name without special characters, e.g. `lyrionmusicserver`, is accepted as alias, as well as the short form `fah` for Folding@Home.
- **Legacy ID**: Former numeric software ID, still accepted by DietPi-Software for backwards compatibility. Not assigned to new software titles.
- **Title**: Software name
- **Install method**: E.g. APT, APT (custom repo), DEB (outside of repo), binary download, source build
- **Version**: The version DietPi-Software currently installs
- **Source**: Download/Source links to check for current versions, if applicable
- **Update method** (relevant for non-package installs only): E.g. Internal UI/CLI updater, external updater, re-download/install
- **Reinstall**: If/on which version DietPi-Update will reinstall this software title

#### ToDo
- **Reinstall handling**: E.g. Overwrite, Merge, config/data backup, Skip, ask user

| ID | Legacy ID | Title | Install method | Version | Source | Update method | Reinstall |
|----|-----------|-------|----------------|---------|--------|---------------|-----------|
| `opensshclient` | 0 | OpenSSH Client | APT | | | | |
| `sambaclient` | 1 | Samba Client | APT | | | | |
| `foldingathome` | 2 | Folding@Home | DEB | latest | https://download.foldingathome.org/ | reinstall | 6.31 |
| `mc` | 3 | MC | APT | | | | |
| `fish` | 4 | fish | APT | | | | |
| `alsa` | 5 | ALSA | APT | | | | |
| `x11` | 6 | X11 | APT | | | | |
| `ffmpeg` | 7 | FFmpeg | APT | | | | |
| `javajdk` | 8 | Java JDK | APT | | | | |
| `nodejs` | 9 | Node.js | Installer > tarball | latest | https://github.com/MichaIng/nodejs-linux-installer | reinstall | |
| `amiberrylite` | 10 | Amiberry-Lite | APT (own repo) | latest | https://github.com/BlitterStudio/amiberry-lite/releases | | |
| `gzdoom` | 11 | GZDoom | APT (own repo) | latest | https://github.com/ZDoom/gzdoom | | |
| `rustdeskserver` | 12 | RustDesk Server | DEB (official) | | https://github.com/rustdesk/rustdesk/releases | reinstall | |
| `rustdeskclient` | 13 | RustDesk Client | DEB (official) | | https://github.com/rustdesk/rustdesk/releases | reinstall | |
| `microblogpub` | 16 | microblog.pub | git | Python: v3.11.13 | https://git.sr.ht/~tsileo/microblog.pub | `microblog-pub update` | |
| `git` | 17 | Git | APT | | | | |
| `lxde` | 23 | LXDE | APT | | | | |
| `mate` | 24 | MATE | APT | | | | |
| `xfce` | 25 | Xfce | APT | | | | |
| `gnustep` | 26 | GNUstep | APT | | | | |
| `tasmoadmin` | 27 | TasmoAdmin | tarball | master | https://github.com/reloxx13/TasmoAdmin | internal | skip |
| `tigervncserver` | 28 | TigerVNC Server | APT | | | | 6.9 |
| `xrdp` | 29 | XRDP | APT | | | | 6.8 |
| `nomachine` | 30 | NoMachine | DEB (official) | latest | https://downloads.nomachine.com/ | reinstall | |
| `kodi` | 31 | Kodi | APT | | | | 6.1 |
| `ympd` | 32 | ympd | DEB (own builds) | latest commit | https://github.com/SuperBFG7/ympd/tree/master | | 8.19 | 
| `airsonic` | 33 | Airsonic-Advanced | Binary | latest | https://api.github.com/repos/airsonic/airsonic/releases/latest | | 8.0 |
| `composer` | 34 | Composer | Binary | latest | https://getcomposer.org/composer-stable.phar | | |
| `lms` | 35 | Lyrion Music Server | DEB | latest | http://downloads.slimdevices.com/ | | 6.5 |
| `squeezelite` | 36 | Squeezelite | APT (own repo) | latest | https://github.com/ralph-irving/squeezelite | reinstall | 6.31 |
| `shairportsync` | 37 | Shairport Sync | APT (own repo) | latest | https://github.com/mikebrady/shairport-sync/releases | reinstall | 6.20 | 
| `freshrss` | 38 | FreshRSS | tarball | master | https://github.com/FreshRSS/FreshRSS | reinstall | |
| `readymedia` | 39 | ReadyMedia | APT | | | | 6.12 |
| `ampache` | 40 | Ampache | tarball | master | https://github.com/ampache/ampache | reinstall | |
| `emby` | 41 | Emby | DEB | latest | https://api.github.com/repos/MediaBrowser/Emby.Releases/releases/latest | | |
| `plex` | 42 | Plex Media Server | APT (official repo) | | https://www.plex.tv/media-server-downloads/ | | 6.23 |
| `mumbleserver` | 43 | Mumble Server | APT | | | | |
| `transmission` | 44 | Transmission | APT | | | | |
| `deluge` | 45 | Deluge | APT | | | | 6.22 |
| `qbittorrent` | 46 | qBittorrent | APT | | | | |
| `ocis` | 47 | ownCloud Infinite Scale | tarball | latest | https://github.com/owncloud/ocis/releases | reinstall | |
| `gogs` | 49 | Gogs | tarball (ARMv6/7/RISC-V: own 7z) | latest | https://github.com/gogits/gogs/releases | | |
| `syncthing` | 50 | Syncthing | tarball | latest | https://api.github.com/repos/syncthing/syncthing/releases/latest | | 6.27 |
| `opentyrian` | 51 | OpenTyrian | Binary (own build) | 2.1 | https://github.com/opentyrian/opentyrian/releases | | |
| `cuberite` | 52 | Cuberite | tarball | latest | | | |
| `mineos` | 53 | MineOS | Git clone | | https://github.com/hexparrot/mineos-node | | |
| `phpbb` | 54 | phpBB | tarball | latest | https://www.phpbb.com/downloads/ | web UI | |
| `wordpress` | 55 | WordPress | tarball | latest | https://wordpress.org/download/ | | |
| `sfpg` | 56 | Single File PHP Gallery | zip | latest | https://sye.dk/sfpg/?latest | | |
| `baikal` | 57 | Baïkal | tarball | master | https://github.com/fruux/Baikal | | |
| `tailscale` | 58 | Tailscale | APT (official) | | | | |
| `wifihotspot` | 60 | WiFi Hotspot | APT | | | | |
| `torhotspot` | 61 | Tor Hotspot | APT | | | | |
| `box86` | 62 | Box86 | Source build | latest | https://api.github.com/repos/ptitSeb/box86/tags | | |
| `linuxdash` | 63 | LinuxDash | tarball | master | https://github.com/afaqurk/linux-dash | | |
| `phpsysinfo` | 64 | phpSysInfo | tarball | master | https://github.com/phpsysinfo/phpsysinfo | | |
| `netdata` | 65 | Netdata | APT | | | | 6.20 |
| `rpimonitor` | 66 | RPi-Monitor | DEB | 2.12-r0 | https://github.com/XavierBerger/RPi-Monitor-deb/tree/master/packages | | |
| `firefox` | 67 | Firefox | APT | | | | |
| `remoteit` | 68 | Remote.It | DEB | latest | https://api.github.com/repos/remoteit/installer/releases/latest | reinstall | |
| `rpigpio` | 69 | RPi.GPIO | APT | | | | |
| `wiringpi` | 70 | WiringPi | Source build | master | RPi: https://github.com/WiringPi/WiringPi<br>Odroids: https://github.com/hardkernel/wiringPi | | |
| `webiopi` | 71 | WebIOPi | tarball | master | https://github.com/Freenove/WebIOPi | | |
| `i2c` | 72 | I2C | APT | | | | |
| `fail2ban` | 73 | Fail2Ban | APT | | | | 6.1 |
| `influxdb` | 74 | InfluxDB | APT (official repo) | | https://repos.influxdata.com/debian/ | | |
| `lasp` | 75 | LASP | META | | | | |
| `lamp` | 76 | LAMP | META | | | | |
| `grafana` | 77 | Grafana | APT (official repo)<br>ARMv6: DEB (official) | latest | https://grafana.com/grafana/download | ARMv6: reinstall | 6.27 |
| `lesp` | 78 | LESP | META | | | | |
| `lemp` | 79 | LEMP | META | | | | |
| `ubooquity` | 80 | Ubooquity | Binary | latest | https://vaemendis.net/ubooquity/static2/download | | |
| `llsp` | 81 | LLSP | META | | | | |
| `llmp` | 82 | LLMP | META | | | | |
| `apache` | 83 | Apache | APT | | | | |
| `lighttpd` | 84 | Lighttpd | APT | | | | |
| `nginx` | 85 | Nginx | APT | | | | |
| `roonextensionmanager` | 86 | Roon Extension Manager | Installer | | | | |
| `sqlite` | 87 | SQLite | APT | | | | |
| `mariadb` | 88 | MariaDB | APT | | | | |
| `php` | 89 | PHP | APT | | | | 6.23 |
| `phpmyadmin` | 90 | phpMyAdmin | tarball | latest | https://api.github.com/repos/phpmyadmin/phpmyadmin/releases/latest | | 6.27 |
| `redis` | 91 | Redis | APT | | | | |
| `certbot` | 92 | Certbot | APT | | | | |
| `pihole` | 93 | Pi-hole | Installer | | http://install.pi-hole.net | pihole -up | |
| `proftpd` | 94 | ProFTPD | APT | | | | |
| `vsftpd` | 95 | vsftpd | APT | | | | |
| `sambaserver` | 96 | Samba Server | APT | | | | 6.20 |
| `openvpn` | 97 | OpenVPN | APT | | | | |
| `haproxy` | 98 | HAProxy | APT (own repo) | latest 3.x | https://www.haproxy.org/download/ | | 10.8 |
| `prometheusnodeexporter` | 99 | Prometheus Node Exporter | tarball | latest | https://api.github.com/repos/prometheus/node_exporter/releases/latest | | |
| `pijuice` | 100 | PiJuice | APT | | | | |
| `logrotate` | 101 | Logrotate | APT | | | | |
| `rsyslog` | 102 | Rsyslog | APT | | | | |
| `dietpiramlog` | 103 | DietPi-RAMlog | Internal | | | | |
| `dropbear` | 104 | Dropbear | APT | | | | |
| `opensshserver` | 105 | OpenSSH Server | APT | | | | |
| `lidarr` | 106 | Lidarr | tarball | latest | https://api.github.com/repos/Lidarr/Lidarr/releases | | 6.18 |
| `rtorrent` | 107 | rTorrent | tarball | latest | https://api.github.com/repos/Novik/ruTorrent/releases/latest | reinstall | |
| `amiberry` | 108 | Amiberry | APT (own repo) | latest | https://github.com/BlitterStudio/amiberry/releases | | |
| `nfsserver` | 109 | NFS Server | APT | | | | |
| `nfsclient` | 110 | NFS Client | APT | | | | |
| `urbackupserver` | 111 | UrBackup Server | APT (official repo) | | https://download.opensuse.org/repositories/home:/uroni/ | | 6.4 |
| `dxxrebirth` | 112 | DXX-Rebirth | 7z (own build) | 0.58.1 | https://github.com/dxx-rebirth/dxx-rebirth | | |
| `chromium` | 113 | Chromium | APT | | | | 6.19 |
| `nextcloud` | 114 | Nextcloud | tarball | latest | https://download.nextcloud.com/server/releases/ | | 6.23 |
| `webmin` | 115 | Webmin | APT (official repo) | | https://download.webmin.com/download/repository | | 6.26 |
| `medusa` | 116 | Medusa | tarball | master | https://github.com/pymedusa/Medusa | | 6.12 |
| `pivpn` | 117 | PiVPN | Installer | | https://install.pivpn.io | | |
| `mopidy` | 118 | Mopidy | APT (official repo) | | https://docs.mopidy.com/en/latest/installation/debian/ | | 6.5 |
| `cava` | 119 | CAVA | APT | | | | 6.9 |
| `realvncserver` | 120 | RealVNC Server | APT | | | | 6.9 |
| `roonbridge` | 121 | Roon Bridge | tarball | | http://kb.roonlabs.com/LinuxInstall | | 6.18 |
| `nodered` | 122 | Node-RED | NPM | | | | |
| `mosquitto` | 123 | Mosquitto | APT | | | | 6.33 |
| `naadaemon` | 124 | NAA Daemon | DEB | latest | https://www.signalyst.eu/bins/naa/linux/ | | 6.20 |
| `synapse` | 125 | Synapse | pip | | | | |
| `adguardhome` | 126 | AdGuard Home | tarball | latest | https://github.com/AdguardTeam/AdGuardHome/releases | | |
| `birdnetgo` | 127 | BirdNET-Go | tarball | | https://github.com/tphakala/birdnet-go/releases | | Nightly Build 20251028 |
| `mpd` | 128 | MPD | APT | | | | 6.20 |
| `ompd` | 129 | O!MPD | tarball | master | | | 6.25 |
| `python3` | 130 | Python 3 | Installer | latest | https://bootstrap.pypa.io/get-pip.py | | |
| `blynkserver` | 131 | Blynk Server | Binary | latest | https://api.github.com/repos/blynkkk/blynk-server/releases/latest | | 6.20 |
| `aria2` | 132 | Aria2 | APT | | | | 6.26 |
| `yacy` | 133 | YaCy | tarball | latest | https://yacy.net/download_installation/ | | |
| `dockercompose` | 134 | Docker Compose | APT (official) | | https://download.docker.com/linux/debian/dists/ | | |
| `icecast` | 135 | Icecast | APT | | | | |
| `motioneye` | 136 | motionEye | pip | | | | |
| `mjpgstreamer` | 137 | mjpg-streamer | Source build | master | https://github.com/jacksonliam/mjpg-streamer | | |
| `virtualhere` | 138 | VirtualHere | Binary | | https://virtualhere.com/usb_server_software | | |
| `sabnzbd` | 139 | SABnzbd | tarball | master | https://github.com/sabnzbd/sabnzbd/releases | | 6.23 |
| `domoticz` | 140 | Domoticz | tarball | stable | https://www.domoticz.com/downloads/ | | |
| `adsbfeeder` | 141 | ADS-B Feeder | Git clone | | https://github.com/dirkhh/adsb-feeder-image/tree/dietpi | | |
| `microk8s` | 142 | MicroK8s | snap | latest | https://microk8s.io/ | | | 
| `koel` | 143 | Koel | tarball | latest | https://github.com/phanan/koel/releases | | 6.12 |
| `sonarr` | 144 | Sonarr | APT (official)<br>ARMv8: tarball (official) | | http://apt.sonarr.tv/dists/develop/<br>http://download.sonarr.tv/v2/develop/mono/ | | 6.18 |
| `radarr` | 145 | Radarr | tarball | latest | https://api.github.com/repos/Radarr/Radarr/releases/latest | web UI updater | 3.34 |
| `tautulli` | 146 | Tautulli | Git clone | master | https://github.com/Tautulli/Tautulli | | 6.33 |
| `jackett` | 147 | Jackett | tarball | latest | https://api.github.com/repos/Jackett/Jackett/releases/latest | | 6.27 |
| `mympd` | 148 | myMPD | Installer | master | https://github.com/jcorporation/myMPD | | 6.25 |
| `nzbget` | 149 | NZBGet | Installer | | https://nzbget.net/download/nzbget-latest-bin-linux.run | | 6.12 |
| `mono` | 150 | Mono | APT (official repo) | | https://download.mono-project.com/repo/debian/ | | |
| `prowlarr` | 151 | Prowlarr | tarball | latest | https://api.github.com/repos/Prowlarr/Prowlarr/releases | web UI updater | |
| `avahidaemon` | 152 | Avahi-Daemon | APT | | | | |
| `octoprint` | 153 | OctoPrint | pip | | | | 6.34 |
| `roonserver` | 154 | Roon Server | tarball | | https://help.roonlabs.com/portal/en/kb/articles/linux-install#Downloads | | 6.12 |
| `htpcmanager` | 155 | HTPC Manager | Git clone | master2 | https://github.com/HTPC-Manager/HTPC-Manager | | |
| `steam` | 156 | Steam | APT<br>ARM: DPKG (self-hosted) | ARM: 1.0.0.68-1 | ARM: https://packages.debian.org/bullseye/steam | | |
| `homeassistant` | 157 | Home Assistant | pip | Python: v3.13.8 | | | 6.27 |
| `minio` | 158 | MinIO | Binary | latest | https://dl.minio.io/server/minio/release/ | reinstall | |
| `alloguifull` | 159 | Allo GUI full | tarball | latest | https://api.github.com/repos/MichaIng/DietPi-AlloGUI/tags | reinstall | 8.18 |
| `allogui` | 160 | Allo GUI | tarball | latest | https://api.github.com/repos/MichaIng/DietPi-AlloGUI/tags | reinstall | 8.18 |
| `fuguhub` | 161 | FuguHub | Installer | | https://fuguhub.com/download.lsp | | |
| `docker` | 162 | Docker | APT (official) | | https://download.docker.com/linux/debian/dists/ | | |
| `gmediarender` | 163 | GMediaRender | APT (own repo) | latest | https://github.com/hzeller/gmrender-resurrect/releases | | |
| `nukkit` | 164 | Nukkit | Binary | last stable | https://ci.nukkitx.com/job/NukkitX/job/Nukkit/job/master/lastStableBuild/artifact/target/nukkit-1.0-SNAPSHOT.jar | | |
| `gitea` | 165 | Gitea | Binary | latest | https://api.github.com/repos/go-gitea/gitea/releases/latest | | 6.25 |
| `pispc` | 166 | PI-SPC | WiringPi | | | | 6.8 |
| `raspotify` | 167 | Raspotify | APT (official repo) | | https://dtcooper.github.io/raspotify/#hard-installation | | |
| `nextcloudtalk` | 168 | Nextcloud Talk | Nextcloud store | | https://apps.nextcloud.com | | |
| `lazylibrarian` | 169 | LazyLibrarian | pip | | https://github.com/lazylibrarian/LazyLibrarian | | |
| `unrar` | 170 | UnRAR | APT, Raspbian: self-hosted | | | | |
| `frp` | 171 | frp | tarball | | https://github.com/fatedier/frp/blob/dev/README.md | | |
| `wireguard` | 172 | WireGuard | APT | | | | |
| `lxqt` | 173 | LXQt | APT | | | | |
| `gimp` | 174 | GIMP | APT | | | | |
| `xfcepowermanager` | 175 | Xfce Power Manager | APT | | | | |
| `uptimekuma` | 176 | Uptime Kuma | APT | latest | https://github.com/louislam/uptime-kuma/releases | reinstall | |
| `forgejo` | 177 | Forgejo | Binary | latest | https://codeberg.org/api/v1/repos/forgejo/forgejo/releases/latest | reinstall | 9.5 |
| `jellyfin` | 178 | Jellyfin | APT (official repo) | | https://repo.jellyfin.org/debian/ | | |
| `komga` | 179 | Komga | jar | latest | https://api.github.com/repos/gotson/komga/releases/latest | | |
| `bazarr` | 180 | Bazarr | Git clone | master | https://github.com/morpheus65535/bazarr.git | | |
| `papermc` | 181 | PaperMC | jar | latest | https://papermc.io/ci/ | | |
| `unbound` | 182 | Unbound | APT | | | | |
| `vaultwarden` | 183 | vaultwarden | DEB (own builds) | latest | https://api.github.com/repos/dani-garcia/vaultwarden/releases/latest | | 7.2 |
| `torrelay` | 184 | Tor Relay | APT | | | | |
| `portainer` | 185 | Portainer | docker run | | | | |
| `kubo` | 186 | Kubo | binary | latest | https://api.github.com/repos/ipfs/kubo/releases/latest | | |
| `cups` | 187 | CUPS | APT | | | | |
| `go` | 188 | Go | tarball | latest | https://golang.org/dl | | |
| `vscodium` | 189 | VSCodium | APT | | | | |
| `beets` | 190 | Beets | APT | | https://beets.io/ | | |
| `snapcastserver` | 191 | Snapcast Server | DEB | latest | https://github.com/badaix/snapcast | reinstall | |
| `snapcastclient` | 192 | Snapcast Client | DEB | latest | https://github.com/badaix/snapcast | reinstall | |
| `k3s` | 193 | K3s | Installer | | https://k3s.io | | |
| `postgresql` | 194 | PostgreSQL | APT | | | | |
| `ytdlp` | 195 | yt-dlp | binary | latest | https://yt-dl.org/downloads/latest/youtube-dl | | |
| `javajre` | 196 | Java JRE | APT | | | | |
| `box64` | 197 | Box64 | source build | latest | https://github.com/ptitSeb/box64/releases | | |
| `filebrowser` | 198 | File Browser | tarball | latest | https://github.com/filebrowser/filebrowser/releases | | |
| `spotifyd` | 199 | Spotifyd | binary | latest | https://github.com/Spotifyd/spotifyd/releases | | |
| `dietpidashboard` | 200 | DietPi-Dashboard | binary | latest | https://github.com/ravenclaw900/DietPi-Dashboard/releases | reinstall | |
| `zerotier` | 201 | ZeroTier | APT (official) | | | | |
| `rclone` | 202 | Rclone | DEB (official) | latest | https://api.github.com/repos/rclone/rclone/releases/latest | reinstall | |
| `readarr` | 203 | Readarr | tarball | latest | https://api.github.com/repos/Readarr/Readarr/releases | reinstall | |
| `navidrome` | 204 | Navidrome | tarball | latest | https://api.github.com/repos/navidrome/navidrome/releases/latest | reinstall | |
| `homer` | 205 | Homer | zip | latest | https://github.com/bastienwirtz/homer/releases/latest | reinstall | |
| `openhab` | 206 | openHAB | APT (official) | | https://openhab.jfrog.io/artifactory/openhab-linuxpkg | | |
| `moonlightcli` | 207 | Moonlight (CLI) | APT (official) | | https://github.com/moonlight-stream/moonlight-embedded/wiki/Packages | | |
| `moonlightgui` | 208 | Moonlight (GUI) | APT (official) | | https://github.com/moonlight-stream/moonlight-docs/wiki/Installing-Moonlight-Qt-on-Raspberry-Pi-4 | | |
| `restic` | 209 | Restic | binary | latest | https://github.com/restic/restic/releases | | |
| `mediawiki` | 210 | MediaWiki | archive | latest | https://www.mediawiki.org/wiki/Download | | |
| `homebridge` | 211 | Homebridge | APT (official) | | https://repo.homebridge.io/dists/stable/main/binary-amd64/Packages | | |
| `kavita` | 212 | Kavita | tarball | latest | https://github.com/Kareadita/Kavita/releases | | |
| `soju` | 213 | soju | source build | latest | https://github.com/emersion/soju | reinstall | |
| `whodb` | 214 | WhoDB | binary | latest | https://github.com/clidey/whodb/releases | reinstall | |
| `immich` | 215 | Immich | source build | latest | https://github.com/immich-app/immich | reinstall | |
| `immichml` | 216 | Immich Machine Learning | source build | latest | https://github.com/immich-app/immich | reinstall | |
| `uv` | 217 | uv | tarball | latest | https://github.com/astral-sh/uv | reinstall | |
| `prometheus` | 218 | Prometheus | tarball | latest | https://api.github.com/repos/prometheus/prometheus/releases/latest | reinstall | |
| `homebox` | 219 | HomeBox | tarball | latest | https://api.github.com/repos/sysadminsmedia/homebox/releases/latest | reinstall | |
| `scrypted` | 220 | Scrypted | NPM | latest | https://api.github.com/repos/koush/scrypted/releases/latest | reinstall | |
| `paperlessngx` | - | Paperpess-ngx | pip | latest | https://github.com/paperless-ngx/paperless-ngx/releases | reinstall | |
| `yuvomi` | - | Yuvomi | tarball | latest | https://github.com/ulsklyc/yuvomi/releases | reinstall | |
| `solidping` | - | SolidPing | binary | latest | https://github.com/fclairamb/solidping/releases | reinstall | |
| `podman` | - | Podman | APT | | | `apt upgrade` | |