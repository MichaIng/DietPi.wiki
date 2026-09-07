### DietPi-Software list
#### Collect useful information for developers
- **ID**: DietPi-Software internal ID, which can be used for automated install: `dietpi-software install <id>`
- **Title**: Software name
- **Install method**: E.g. APT, APT (custom repo), DEB (outside of repo), binary download, source build
- **Version**: The version DietPi-Software currently installs
- **Source**: Download/Source links to check for current versions, if applicable
- **Update method** (relevant for non-package installs only): E.g. Internal UI/CLI updater, external updater, re-download/install
- **Reinstall**: If/on which version DietPi-Update will reinstall this software title

#### ToDo
- **Reinstall handling**: E.g. Overwrite, Merge, config/data backup, Skip, ask user

| ID  | Title | Install method | Version | Source | Update method | Reinstall |
|-----|-------|----------------|---------|--------|---------------|-----------|
| 0   | OpenSSH Client | APT | | | | |
| 1   | Samba Client | APT | | | | |
| 2   | Folding@Home | DEB | latest | https://download.foldingathome.org/ | reinstall | 6.31 |
| 3   | MC | APT | | | | |
| 4   | fish | APT | | | | |
| 5   | ALSA | APT | | | |
| 6   | X.Org X server | APT | | | | |
| 7   | FFmpeg | APT | | | | |
| 8   | Java JDK | APT | | | | |
| 9   | Node.js | Installer > tarball | latest | https://github.com/MichaIng/nodejs-linux-installer | reinstall | |
| 10  | Amiberry-Lite | APT (own repo) | latest | https://github.com/BlitterStudio/amiberry-lite/releases | | |
| 11  | GZDoom | APT (own repo) | latest | https://github.com/ZDoom/gzdoom | | |
| 12  | RustDesk Server | DEB (official) | | https://github.com/rustdesk/rustdesk/releases | reinstall | |
| 13  | RustDesk Client | DEB (official) | | https://github.com/rustdesk/rustdesk/releases | reinstall | |
| 16  | microblog.pub | git | Python: v3.11.13 | https://git.sr.ht/~tsileo/microblog.pub | `microblog-pub update` | |
| 17  | Git | APT | | | | |
| 23  | LXDE | APT | | | | |
| 24  | MATE | APT | | | | |
| 25  | Xfce | APT | | | | |
| 26  | GNUstep | APT | | | | |
| 27  | TasmoAdmin | tarball | master | https://github.com/reloxx13/TasmoAdmin | internal | skip |
| 28  | TigerVNC Server | APT | | | | 6.9 |
| 29  | XRDP | APT | | | | 6.8 |
| 30  | NoMachine | DEB (official) | latest | https://downloads.nomachine.com/ | reinstall | |
| 31  | Kodi | APT | | | | 6.1 |
| 32  | ympd | DEB (own builds) | latest commit | https://github.com/SuperBFG7/ympd/tree/master | | 8.19 | 
| 33  | Airsonic | Binary | latest | https://api.github.com/repos/airsonic/airsonic/releases/latest | | 8.0 |
| 34  | PHP Composer | Binary | latest | https://getcomposer.org/composer-stable.phar | | |
| 35  | Lyrion Music Server | DEB | latest | http://downloads.slimdevices.com/ | | 6.5 |
| 36  | Squeezelite | APT (own repo) | latest | https://github.com/ralph-irving/squeezelite | reinstall | 6.31 |
| 37  | Shairport Sync | APT (own repo) | latest | https://github.com/mikebrady/shairport-sync/releases | reinstall | 6.20 | 
| 38  | FreshRSS | tarball | master | https://github.com/FreshRSS/FreshRSS | reinstall | |
| 39  | ReadyMedia | APT | | | | 6.12 |
| 40  | Ampache | tarball | master | https://github.com/ampache/ampache | reinstall | |
| 41  | Emby Server | DEB | latest | https://api.github.com/repos/MediaBrowser/Emby.Releases/releases/latest | | |
| 42  | Plex Media Server | APT (official repo) | | https://www.plex.tv/media-server-downloads/ | | 6.23 |
| 43  | Murmur | APT | | | | |
| 44  | Transmission | APT | | | | |
| 45  | Deluge | APT | | | | 6.22 |
| 46  | qBittorrent | APT | | | | |
| 47  | ownCloud Infinite Scale | tarball | latest | https://github.com/owncloud/ocis/releases | reinstall | |
| 49  | Gogs | tarball (ARMv6/7/RISC-V: own 7z) | latest | https://github.com/gogits/gogs/releases | | |
| 50  | Syncthing | tarball | latest | https://api.github.com/repos/syncthing/syncthing/releases/latest | | 6.27 |
| 51  | OpenTyrian | Binary (own build) | 2.1 | https://github.com/opentyrian/opentyrian/releases | | |
| 52  | Cuberite | tarball | latest | | | |
| 53  | MineOS | Git clone | | https://github.com/hexparrot/mineos-node | | |
| 54  | phpBB | tarball | latest | https://www.phpbb.com/downloads/ | web UI | |
| 55  | WordPress | tarball | latest | https://wordpress.org/download/ | | |
| 56  | Single File PHP Gallery | zip | latest | https://sye.dk/sfpg/?latest | | |
| 57  | BaiKal | tarball | master | https://github.com/fruux/Baikal | | |
| 58  | Tailscale | APT (official) | | | | |
| 60  | hostapd | APT | | | | |
| 61  | Tor Hotspot | APT | | | | |
| 62  | Box86 | Source build | latest | https://api.github.com/repos/ptitSeb/box86/tags | | |
| 63  | LinuxDash | tarball | master | https://github.com/afaqurk/linux-dash | | |
| 64  | phpSysInfo | tarball | master | https://github.com/phpsysinfo/phpsysinfo | | |
| 65  | Netdata | APT | | | | 6.20 |
| 66  | RPi-Monitor | DEB | 2.12-r0 | https://github.com/XavierBerger/RPi-Monitor-deb/tree/master/packages | | |
| 67  | Firefox | APT | | | | |
| 68  | Remot3.it | DEB | latest | https://api.github.com/repos/remoteit/installer/releases/latest | reinstall | |
| 69  | RPi.GPIO | APT | | | | |
| 70  | WiringPi | Source build | master | RPi: https://github.com/WiringPi/WiringPi<br>Odroids: https://github.com/hardkernel/wiringPi | | |
| 71  | WebIOPi | tarball | master | https://github.com/Freenove/WebIOPi | | |
| 72  | I2C | APT | | | | |
| 73  | Fail2Ban | APT | | | | 6.1 |
| 74  | InfluxDB | APT (official repo) | | https://repos.influxdata.com/debian/ | | |
| 75  | LASP | META | | | | |
| 76  | LAMP | META | | | | |
| 77  | Grafana | APT (official repo)<br>ARMv6: DEB (official) | latest | https://grafana.com/grafana/download | ARMv6: reinstall | 6.27 |
| 78  | LESP | META | | | | |
| 79  | LEMP | META | | | | |
| 80  | Ubooquity | Binary | latest | https://vaemendis.net/ubooquity/static2/download | | |
| 81  | LLSP | META | | | | |
| 82  | LLMP | META | | | | |
| 83  | Apache2 | APT | | | | |
| 84  | Lighttpd | APT | | | | |
| 85  | nginx | APT | | | | |
| 86  | Roon Extension Manager | Installer | | | | |
| 87  | SQLite | APT | | | | |
| 88  | MariaDB | APT | | | | |
| 89  | PHP | APT (Stretch: sury.org) | | | | 6.23 |
| 90  | phpMyAdmin | tarball | latest | https://api.github.com/repos/phpmyadmin/phpmyadmin/releases/latest | | 6.27 |
| 91  | Redis | APT | | | | |
| 92  | Certbot | APT | | | | |
| 93  | Pi-hole | Installer | | http://install.pi-hole.net | pihole -up | |
| 94  | ProFTPD | APT | | | | |
| 95  | vsftpd | APT | | | | |
| 96  | Samba Server | APT | | | | 6.20 |
| 97  | OpenVPN | APT | | | | |
| 98  | HAProxy | Source build | latest 3.x | https://www.haproxy.org/download/ | reinstall | 6.29 |
| 99  | Prometheus Node Exporter | tarball | latest | https://api.github.com/repos/prometheus/node_exporter/releases/latest | | |
| 100 | PiJuice | APT | | | | |
| 101 | Logrotate | APT | | | | |
| 102 | Rsyslog | APT | | | | |
| 103 | DietPi-RAMlog | Internal | | | | |
| 104 | Dropbear | APT | | | | |
| 105 | OpenSSH Server | APT | | | | |
| 106 | Lidarr | tarball | latest | https://api.github.com/repos/Lidarr/Lidarr/releases | | 6.18 |
| 107 | rTorrent | tarball | latest | https://api.github.com/repos/Novik/ruTorrent/releases/latest | reinstall | |
| 108 | Amiberry | APT (own repo) | latest | https://github.com/BlitterStudio/amiberry/releases | | |
| 109 | NFS Server | APT | | | | |
| 110 | NFS Client | APT | | | | |
| 111 | UrBackup Server | APT (official repo) | | https://download.opensuse.org/repositories/home:/uroni/ | | 6.4 |
| 112 | DXX-Rebirth | 7z (own build) | 0.58.1 | https://github.com/dxx-rebirth/dxx-rebirth | | |
| 113 | Chromium | APT | | | | 6.19 |
| 114 | Nextcloud | tarball | latest | https://download.nextcloud.com/server/releases/ | | 6.23 |
| 115 | Webmin | APT (official repo) | | https://download.webmin.com/download/repository | | 6.26 |
| 116 | Medusa | tarball | master | https://github.com/pymedusa/Medusa | | 6.12 |
| 117 | PiVPN | Installer | | https://install.pivpn.io | |
| 118 | Mopidy | APT (official repo) | | https://docs.mopidy.com/en/latest/installation/debian/ | | 6.5 |
| 119 | CAVA | APT | | | | 6.9 |
| 120 | RealVNC Server | APT | | | | 6.9 |
| 121 | Roon Bridge | tarball | | http://kb.roonlabs.com/LinuxInstall | | 6.18 |
| 122 | Node-RED | NPM | | | | |
| 123 | Mosquitto | APT | | | | 6.33 |
| 124 | NAA Daemon | DEB | latest | https://www.signalyst.eu/bins/naa/linux/ | | 6.20 |
| 125 | Synapse | pip | | | | |
| 126 | AdGuard Home | tarball | latest | https://github.com/AdguardTeam/AdGuardHome/releases | | |
| 127 | BirdNET-Go | tarball | | https://github.com/tphakala/birdnet-go/releases | | Nightly Build 20251028 |
| 128 | MPD | APT | | | | 6.20 |
| 129 | O!MPD | tarball | master | | | 6.25 |
| 130 | Python 3 pip | Installer | latest | https://bootstrap.pypa.io/get-pip.py | | |
| 131 | Blynk Server | Binary | latest | https://api.github.com/repos/blynkkk/blynk-server/releases/latest | | 6.20 |
| 132 | Aria2 | APT | | | | 6.26 |
| 133 | YaCy | tarball | latest | https://yacy.net/download_installation/ | | |
| 134 | Docker Compose | APT (official) | | https://download.docker.com/linux/debian/dists/ | | |
| 135 | IceCast | APT | | | | |
| 136 | MotionEye | pip | | | | |
| 137 | mjpg-streamer | Source build | master | https://github.com/jacksonliam/mjpg-streamer | | |
| 138 | VirtualHere | Binary | | https://virtualhere.com/usb_server_software | | |
| 139 | SABnzbd | tarball | master | https://github.com/sabnzbd/sabnzbd/releases | | 6.23 |
| 140 | Domoticz | tarball | stable | https://www.domoticz.com/downloads/ | | |
| 141 | ADS-B Feeder | Git clone | | https://github.com/dirkhh/adsb-feeder-image/tree/dietpi | | |
| 142 | MicroK8s | snap | latest | https://microk8s.io/ | | | 
| 143 | Koel | tarball  | latest | https://github.com/phanan/koel/releases | | 6.12 |
| 144 | Sonarr | APT (official)<br>ARMv8: tarball (official) | | http://apt.sonarr.tv/dists/develop/<br>http://download.sonarr.tv/v2/develop/mono/ | | 6.18 |
| 145 | Radarr | tarball | latest | https://api.github.com/repos/Radarr/Radarr/releases/latest | web UI updater | 3.34 |
| 146 | Tautulli | Git clone | master | https://github.com/Tautulli/Tautulli | | 6.33 |
| 147 | Jackett | tarball | latest | https://api.github.com/repos/Jackett/Jackett/releases/latest | | 6.27 |
| 148 | myMPD | Installer | master | https://github.com/jcorporation/myMPD | | 6.25 |
| 149 | NZBGet | Installer | | https://nzbget.net/download/nzbget-latest-bin-linux.run | | 6.12 |
| 150 | Mono | APT (official repo) | | https://download.mono-project.com/repo/debian/ | | |
| 151 | Prowlarr | tarball | latest | https://api.github.com/repos/Prowlarr/Prowlarr/releases | web UI updater | |
| 152 | Avahi-Daemon | APT | | | | |
| 153 | OctoPrint | pip | | | | 6.34 |
| 154 | Roon Server | tarball | | https://help.roonlabs.com/portal/en/kb/articles/linux-install#Downloads | | 6.12 |
| 155 | HTPC Manager | Git clone | master2 | https://github.com/HTPC-Manager/HTPC-Manager | | |
| 156 | Steam | APT<br>ARM: DPKG (self-hosted) | ARM: 1.0.0.68-1 | ARM: https://packages.debian.org/bullseye/steam | | |
| 157 | Home Assistant | pip | Python: v3.13.8 | | | 6.27 |
| 158 | Minio | Binary | latest | https://dl.minio.io/server/minio/release/ | reinstall | |
| 159 | Allo GUI full | tarball | latest | https://api.github.com/repos/MichaIng/DietPi-AlloGUI/tags | reinstall | 8.18 |
| 160 | Allo GUI | tarball | latest | https://api.github.com/repos/MichaIng/DietPi-AlloGUI/tags | reinstall | 8.18 |
| 161 | FuguHub | Installer | | https://fuguhub.com/download.lsp | | |
| 162 | Docker | APT (official) | | https://download.docker.com/linux/debian/dists/ | | |
| 163 | GMediaRender | APT (own repo) | latest | https://github.com/hzeller/gmrender-resurrect/releases | | |
| 164 | Nukkit | Binary | last stable | https://ci.nukkitx.com/job/NukkitX/job/Nukkit/job/master/lastStableBuild/artifact/target/nukkit-1.0-SNAPSHOT.jar | | |
| 165 | Gitea | Binary | latest | https://api.github.com/repos/go-gitea/gitea/releases/latest | | 6.25 |
| 166 | PI-SPC | WiringPi | | | | 6.8 |
| 167 | Raspotify | APT (official repo) | | https://dtcooper.github.io/raspotify/#hard-installation | | |
| 168 | Nextcloud Talk | Nextcloud store | | https://apps.nextcloud.com | | |
| 169 | LazyLibrarian | pip | | https://github.com/lazylibrarian/LazyLibrarian | | |
| 170 | UnRAR | APT, Raspbian: self-hosted | | | | |
| 171 | frp | tarball | | https://github.com/fatedier/frp/blob/dev/README.md | | |
| 172 | WireGuard | APT (Bullseye repo) | | | | |
| 173 | LXQt | APT | | | | |
| 174 | GIMP | APT | | | | |
| 175 | Xfce4 Power | APT | | | | |
| 176 | Uptime Kuma | APT | latest | https://github.com/louislam/uptime-kuma/releases | reinstall | |
| 177 | Forgejo | Binary | latest | https://codeberg.org/api/v1/repos/forgejo/forgejo/releases/latest | reinstall | 9.5 |
| 178 | Jellyfin | APT (official repo) | | https://repo.jellyfin.org/debian/ | | |
| 179 | Komga | jar | latest | https://api.github.com/repos/gotson/komga/releases/latest | | |
| 180 | Bazarr | Git clone | master | https://github.com/morpheus65535/bazarr.git | | |
| 181 | PaperMC | jar | lastest | https://papermc.io/ci/ | | |
| 182 | Unbound | APT | | | | |
| 183 | vaultwarden | DEB (own builds) | latest | https://api.github.com/repos/dani-garcia/vaultwarden/releases/latest | | 7.2 |
| 184 | Tor Relay | APT | | | | |
| 185 | Portainer | docker run | | | | |
| 186 | IPFS Node | binary | latest | https://dist.ipfs.io/go-ipfs | | |
| 187 | CUPS | APT | | | | |
| 188 | Go | tarball | latest | https://golang.org/dl | | |
| 189 | VSCodium | APT | | | | |
| 190 | Beets | APT | | https://beets.io/ | | |
| 191 | Snapcast Server | DEB | latest | https://github.com/badaix/snapcast | reinstall | |
| 192 | Snapcast Client | DEB | latest | https://github.com/badaix/snapcast | reinstall | |
| 193 | K3s | Installer | | https://k3s.io | | |
| 194 | PostgreSQL | APT | | | | |
| 195 | youtube-dl | binary | latest | https://yt-dl.org/downloads/latest/youtube-dl | | |
| 196 | Java JRE | APT | | | | |
| 197 | Box64 | source build | latest | https://github.com/ptitSeb/box64/releases | | |
| 198 | File Browser | tarball | latest | https://github.com/filebrowser/filebrowser/releases | | |
| 199 | Spotifyd | binary | latest | https://github.com/Spotifyd/spotifyd/releases | | |
| 200 | DietPi-Dashboard | binary | latest | https://github.com/ravenclaw900/DietPi-Dashboard/releases | reinstall | |
| 201 | ZeroTier | APT (official) | | | | |
| 202 | Rclone | DEB (official) | latest | https://api.github.com/repos/rclone/rclone/releases/latest | reinstall | |
| 203 | Readarr | tarball | latest | https://api.github.com/repos/Readarr/Readarr/releases | reinstall | |
| 204 | Navidrome | tarball | latest | https://api.github.com/repos/navidrome/navidrome/releases/latest | reinstall | |
| 205 | Homer | zip | latest | https://github.com/bastienwirtz/homer/releases/latest | reinstall | |
| 206 | openHAB | APT (official) | | https://openhab.jfrog.io/artifactory/openhab-linuxpkg | | |
| 207 | Moonlight (CLI) | APT (official) | | https://github.com/moonlight-stream/moonlight-embedded/wiki/Packages | | |
| 208 | Moonlight (GUI) | APT (official) | | https://github.com/moonlight-stream/moonlight-docs/wiki/Installing-Moonlight-Qt-on-Raspberry-Pi-4 | | |
| 209 | Restic | binary | latest | https://github.com/restic/restic/releases | | |
| 210 | MediaWiki | archive | latest | https://www.mediawiki.org/wiki/Download | | |
| 211 | Homebridge| APT (official) | | https://repo.homebridge.io/dists/stable/main/binary-amd64/Packages | | |
| 212 | Kavita | tarball | latest | https://github.com/Kareadita/Kavita/releases | | |
| 213 | soju | source build | latest | https://github.com/emersion/soju | reinstall | |
| 214 | WhoDB | binary | latest | https://github.com/clidey/whodb | reinstall | |
| 215 | Immich | source build | latest | https://github.com/immich-app/immich | reinstall | |
| 216 | Immich Machine Learning | source build | latest | https://github.com/immich-app/immich | reinstall | |
| 217 | UV | tarball | latest | https://github.com/astral-sh/uv | reinstall | |
| 218 | Prometheus | tarball | latest | https://api.github.com/repos/prometheus/prometheus/releases/latest | reinstall | |
| 219 | HomeBox | tarball | latest | https://api.github.com/repos/sysadminsmedia/homebox/releases/latest | reinstall | |
| 220 | Scrypted | NPM | latest | https://api.github.com/repos/koush/scrypted/releases/latest | reinstall | |