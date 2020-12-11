### DietPi-Software list (WIP)
#### Collect useful information for developers
- **ID**: DietPi-Software internal ID, which can be used for automated install: `dietpi-software install <id>`
- **Title**: Software name
- **Version**: The version DietPi-Software currently installs
- **Source**: Download/Source links to check for current versions, if applicable
- **Reinstall**: If/on which version DietPi-Update will reinstall this software title

#### WIP
- **Install method**: E.g. APT, APT (custom repo), DPKG (outside of repo), binary download, source build

#### ToDo
- **Update method** (relevant for non-package installs only): E.g. Internal UI/CLI updater, external updater, re-download/install
- **Reinstall handling**: E.g. Overwrite, Merge, config/data backup, Skip, ask user

| ID  | Title | Install method | Version | Source | Update method | Reinstall |
|-----|-------|----------------|---------|--------|---------------|-----------|
| 0   | OpenSSH Client | APT | | | | |
| 1   | Samba Client | APT | | | | |
| 2   | Folding@Home | DEB | latest 7.6 | https://download.foldingathome.org/releases/public/release/fahclient/debian-stable-64bit/ | manual | 6.31 |
| 3   | MC | APT | | | | |
| 4   | ViFM | APT | | | | 6.19 |
| 5   | ALSA | APT | | | |
| 6   | Xserver | APT | | | | |
| 7   | FFmpeg | APT | | | | |
| 8   | Java | APT | | | | |
| 9   | Node.js | Installer > tarball | latest | https://github.com/MichaIng/nodejs-linux-installer | | |
| 10  | iftop | APT | | | | |
| 11  | IPTraf | APT | | | | |
| 12  | Iperf | APT | | | | |
| 13  | MTR-Tiny | APT | | | | |
| 14  | nLoad | APT | | | | |
| 15  | tcpdump | APT | | | | |
| 16  | Build-Essentials | APT | | | | |
| 17  | Git | APT | | | | |
| 18  | Emacs | APT | | | | |
| 19  | Jed | APT | | | | |
| 20  | Vim | APT | | | | |
| 21  | Vim-Tiny | APT | | | | |
| 22  | QuiteRSS | APT | | | | |
| 23  | LXDE | APT | | | | |
| 24  | MATE | APT | | | | |
| 25  | Xfce | APT | | | | |
| 26  | GNUstep | APT | | | | |
| 27  | TasmoAdmin | tarball | master | https://github.com/reloxx13/TasmoAdmin | internal | skip |
| 28  | TigerVNC Server | APT | | | | 6.9 |
| 29  | XRDP | APT | | | | 6.8 |
| 30  | NoMachine | DEB (self-hosted) | 6.12.3 | https://www.nomachine.com/download | | |
| 31  | Kodi | APT | | | | 6.1 |
| 32  | ympd | Own build | 1.2.3 | https://github.com/notandy/ympd/releases | | 6.12 | 
| 32  | LibSSL1.1.0 | DEB (self-hosted) | 1.1.0f | https://packages.debian.org/de/stretch/libssl1.1 | | |
| 33  | Airsonic | Binary | latest | https://api.github.com/repos/airsonic/airsonic/releases/latest | | 6.12 |
| 34  | Subsonic | DEB (self-hosted) | 6.1.6 | http://www.subsonic.org/pages/download.jsp | reinstall | 6.23 |
| 35  | Logitech Media Server | DEB | 7.9.1 | http://downloads.slimdevices.com/ | | 6.5 |
| 36  | Squeezelite | DEB (own build) | 1.9.8 | https://github.com/ralph-irving/squeezelite | reinstall | 6.31 |
| 37  | Shairport Sync | DEB (own build) | 3.3.6 | https://github.com/mikebrady/shairport-sync/releases | reinstall | 6.20 | 
| 38  | FreshRSS | tarball | master | https://github.com/FreshRSS/FreshRSS | reinstall | |
| 39  | ReadyMedia | APT | | | | 6.12 |
| 40  | Ampache | tarball | master | https://github.com/ampache/ampache | reinstall | |
| 41  | Emby Server | DEB | latest | https://api.github.com/repos/MediaBrowser/Emby.Releases/releases/latest | | |
| 42  | Plex Media Server       | APT (official repo)                            |                                         | https://www.plex.tv/media-server-downloads/                                               |               | 6.23      | 
| 43  | Murmur                  | APT                                            |                                              |                                                                                           |               |           | 
| 44  | Transmission            | APT                                            |                                              |                                                                                           |               |           | 
| 45  | Deluge                  | APT                                            |                                              |                                                                                           |               | 6.22      | 
| 46  | qBitTorrent             | APT                                            |                                              |                                                                                           |               |           | 
| 47  | ownCloud                | tar (official)                                 | latest                                       | https://download.owncloud.org/community/owncloud-latest.zip                               |               | 6.23      | 
| 48  | Pydio                   | tar (official)                                 | latest                                       | https://download.pydio.com/pub/core/ci/                                                   |               | 6.23      | 
| 49  | Gogs                    | zip (own)                                      | 0.9.141                                      | https://github.com/gogits/gogs/releases                                                   |               |           | 
| 50  | Syncthing               | GitHub archive                                 | latest                                       | https://api.github.com/repos/syncthing/syncthing/releases/latest                          |               | 6.27      | 
| 51  | OpenTyrian              | Binary (own)                                   | 2.1                                          | https://bitbucket.org/opentyrian/opentyrian/downloads/                                    |               |           | 
| 52  | Cuberite                | tar (official)                                 | latest                                  |                                                                                           |               |           | 
| 53  | MineOS                  | Git clone                                      |                                              | https://github.com/hexparrot/mineos-node                                                  |               |           | 
| 54  | phpBB | tarball (official) | 3.3.2 | https://www.phpbb.com/downloads/ | web UI | |
| 55  | Wordpress               | tar (official)                                 | latest                                       | https://wordpress.org/download/                                                           |               |           | 
| 56  | Single File PHP Gallery | 7z (own)                                       | 4.7.1                                        | https://www.sye.dk/sfpg/                                                                  |               |           | 
| 57  | BaiKal                  | GitHub archive                                 | master                                       | https://github.com/fruux/Baikal                                                           |               |           | 
| 58  | Golang Go               | tar (official)                                 | 1.11.13                                       | https://golang.org/dl/                                                                    |               |           | 
| 58  | OpenBazaar              | Go get                                         |                                              |                                                                                           |               |           | 
| 59  | RPi Cam Web Interface   | GitHub archive                                 | master                                       | https://github.com/silvanmelchior/RPi_Cam_Web_Interface/                                  |               | 6.3       | 
| 60  | hostapd                 | APT<br>ARM: Own build                          | 2.5                                          | https://w1.fi/hostapd/                                                                    |               |           | 
| 61  | Tor Hotspot             | APT                                            |                                              |                                                                                           |               |           | 
| 62  | DietPi-Cloudshell       | DietPi internal                                |                                              |                                                                                           |               |           | 
| 63  | LinuxDash               | GitHub archive                                 | master                                       | https://github.com/afaqurk/linux-dash                                                     |               |           | 
| 64  | PhpSysInfo              | GitHub archive                                 | master                                       | https://github.com/phpsysinfo/phpsysinfo                                                  |               |           | 
| 65  | netdata                 | DPKG (own build)                               | 1.11.1                                       | https://github.com/firehol/netdata/releases                                               |               | 6.20      | 
| 66  | RPi-Monitor             | DPKG (GitHub)                                  | 2.12-r0                                      | https://github.com/XavierBerger/RPi-Monitor-deb/tree/master/packages                      |               |           | 
| 67  | No-IP                   | Binary (official)                              | 2.1.9                                        | https://www.noip.com/download?page=linux                                                  |               |           | 
| 68  | Remot3.it/Weaved        | DPKG (official)                                | 1.3-07z1                                     | https://github.com/remoteit/installer/tree/master/Raspbian%20deb                          |               |           | 
| 69  | RPi.GPIO                | APT                                            |                                              |                                                                                           |               |           | 
| 70  | WiringPi                | Source build (official)<br>RPi: own            | master<br>BPi Pro: bananapro<br>RPi: frozen commit |                                                                             |               |           | 
| 71  | WebIOPi                 | tar (official)                                 | 0.7.1                                        | https://sourceforge.net/projects/webiopi/files/                                           |               |           | 
| 72  | I²C                     |                                                |                                              |                                                                                           |               |           | 
| 73  | Fail2Ban                | APT                                            |                                              |                                                                                           |               | 6.1       | 
| 74  | InfluxDB                | APT (official repo)                            |                                              |                                                                                           |               |           | 
| 75  | LASP                    | META                                           |                                              |                                                                                           |               |           | 
| 76  | LAMP                    | META                                           |                                              |                                                                                           |               |           | 
| 77  | Grafana                 | APT (official repo)<br>ARMv6: DPKG (official)  | ARMv6: 6.7.1                            | https://grafana.com/grafana/download                                                      |               | 6.27      | 
| 78  | LESP                    | META                                           |                                              |                                                                                           |               |           | 
| 80  | Ubooquity               | Binary (official)                              | latest                                  | https://vaemendis.net/ubooquity/static2/download                                          |               |           | 
| 81  | LLMP                    | META                                           |                                              |                                                                                           |               |           | 
| 83  | Apache2                 | APT                                            |                                              |                                                                                           |               |           | 
| 84  | Lighttpd                | APT                                            |                                              |                                                                                           |               |           | 
| 85  | Nginx                   | APT                                            |                                              |                                                                                           |               |           | 
| 86  | Roon Extension Manager  |                                                |                                              |                                                                                           |               |           | 
| 87  | SQLite                  | APT                                            |                                              |                                                                                           |               |           | 
| 88  | MariaDB                 | APT                                            |                                              |                                                                                           |               |           | 
| 89  | PHP                     | APT (Stretch: sury.org)                        | 7.3                                     |                                                                                           |               | 6.23      | 
| 90  | phpMyAdmin              | tar (official)                                 | latest                                  |                                                                                           |               | 6.27      | 
| 91  | Redis                   | APT                                            |                                              |                                                                                           |               |           | 
| 92  | CertBot                 | Stretch: APT<br>Jessie: GitHub master          |                                              | https://github.com/certbot/certbot                                                        |               |           | 
| 93  | Pi-hole                 | Installer (official)                           |                                              | http://install.pi-hole.net                                                                |               |           | 
| 94  | ProFTPd                 | APT                                            |                                              |                                                                                           |               |           | 
| 95  | vsFTPD                  | APT                                            |                                              |                                                                                           |               |           | 
| 96  | Samba Server            | APT                                            |                                              |                                                                                           |               | 6.20      | 
| 97  | OpenVPN                 | APT                                            |                                              |                                                                                           |               |           | 
| 98  | HAProxy                 | Source build (official)                        | 2.1.7                                        | https://www.haproxy.org/download/                                                         |               | 6.29      | 
| 99  | emonHub/EmonPi          | GitHub archive                                 |                                              | https://github.com/Fourdee/emonhub                                                        |               |           | 
| 100 | PiJuice                 |                                                |                                              |                                                                                           |               |           | 
| 101 | Log Rotate              |                                                |                                              |                                                                                           |               |           | 
| 102 | Rsyslog                 |                                                |                                              |                                                                                           |               |           | 
| 103 | DietPi-RAMlog           |                                                |                                              |                                                                                           |               |           | 
| 104 | Dropbear                |                                                |                                              |                                                                                           |               |           | 
| 105 | OpenSSH Server          |                                                |                                              |                                                                                           |               |           | 
| 106 | Lidarr                  | tar (official)                                 | latest                                       | https://api.github.com/repos/Lidarr/Lidarr/releases                                       |               | 6.18      | 
| 107 | rTorrent                | tar (official)                                 | latest                                       | https://api.github.com/repos/Novik/ruTorrent/releases/latest                              |               |           | 
| 108 | Amiberry                | 7z (own)                                       | 3.1.2                                         | https://github.com/midwan/amiberry/releases                                               |               | 6.29      | 
| 109 | NFS Server              | APT                                            |                                              |                                                                                           |               |           | 
| 110 | NFS Client              |                                                |                                              |                                                                                           |               |           | 
| 111 | UrBackup Server         | DPKG (official)                                | latest                                  | https://hndl.urbackup.org/Server/latest/                                                  |               | 6.4       | 
| 112 | DXX-Rebirth             | 7z (own)                                       | 0.58.1                                       | https://github.com/dxx-rebirth/dxx-rebirth                                                |               |           | 
| 113 | Chromium                | APT<br>Jessie: DPKG (own)                      | Jessie: v52                                  |                                                                                           |               | 6.19      | 
| 114 | Nextcloud               | tar (official)                                 | latest                                       | https://download.nextcloud.com/server/releases/                                           |               | 6.23      | 
| 115 | Webmin                  | APT (official)                                 | current                                      | https://download.webmin.com/download/repository                                           |               | 6.26      | 
| 116 | Medusa                  | GitHub archive                                 | master                                       | https://github.com/pymedusa/Medusa                                                        |               | 6.12      | 
| 117 | PiVPN                   | Installer (official)                           |                                              | https://install.pivpn.io                                                                  |               |           | 
| 118 | Mopidy                  | APT (official)                                 |                                              | https://docs.mopidy.com/en/latest/installation/debian/                                    |               | 6.5       | 
| 119 | CAVA | DEB (own) | 0.6.1<br>Odroid C2: 0.4.2 | https://github.com/karlstav/cava/releases | | 6.9 |
| 120 | RealVNC Server | APT | | | | 6.9 |
| 121 | Roon Bridge             | tar (official)                                 |                                              | http://kb.roonlabs.com/LinuxInstall                                                       |               | 6.18      | 
| 122 | Node-RED                | NPM                                            |                                              |                                                                                           |               |           | 
| 123 | Mosquitto               | APT                                            |                                              |                                                                                           |               | 6.33      | 
| 124 | NAA Daemon              | DPKG (official)                                | 3.5.6-41                                        | https://www.signalyst.eu/bins/naa/linux/stretch/                                          |               | 6.20      | 
| 125 | Tomcat8                 | APT                                            | v8                                           |                                                                                           |               |           | 
| 126 | LibSSL1.0.0             |                                                |                                              |                                                                                           |               |           | 
| 127 | NeoVim                  |                                                |                                              |                                                                                           |               |           | 
| 128 | MPD                     | Own build<br>Buster: APT                       | 0.20.23 (Stretch)                            | https://www.musicpd.org/download/mpd/stable/                                              |               | 6.20      | 
| 129 | O!MPD                   | GitHub archive                                 | master                                  |                                                                                           |               | 6.25      | 
| 130 | Python Pip              |                                                |                                              |                                                                                           |               |           | 
| 131 | Blynk Server            | GitHub binary                                  | latest                                       | https://api.github.com/repos/blynkkk/blynk-server/releases/latest                         |               | 6.20      | 
| 132 | Aria2                   | APT<br>Jessie: 7z (own)                        | Jessie: 1.30.0                               | https://github.com/aria2/aria2/releases<br>https://github.com/ziahamza/webui-aria2        |               | 6.26      | 
| 133 | YaCy                    | tar (official)                                 | 1.922                                   | https://yacy.net/download_installation/                                                   |               |           | 
| 134 | Tonido                  | tar (official)                                 |                                              | https://www.tonido.com/                                                                   |               | 6.1       | 
| 135 | IceCast                 | APT                                            |                                              |                                                                                           |               |           | 
| 136 | MotionEye               | pip install                                    | 4.1.1                                        |                                                                                           |               |           | 
| 137 | CloudPrint              | APT<br>Jessie: APT (3rd party repo)            |                                              | https://davesteele.github.io/cloudprint-service/                                          |               | 6.9       | 
| 138 | VirtualHere             | Binary (official)                              |                                              | https://virtualhere.com/usb_server_software                                               |               |           | 
| 139 | SABnzbd                 | GitHub archive                                 | master                                        | https://github.com/sabnzbd/sabnzbd/releases                                               |               | 6.23      | 
| 140 | Domoticz                | tar (official)                                 | stable                                  | https://www.domoticz.com/downloads/
| 141 | Spotify Connect Web     | GitHub archive                                 | Alpha 0.0.4                             | https://github.com/Fornoth/spotify-connect-web/releases                                   |               |           | 
| 142 | CouchPotato             | GitHub archive                                 | master                                       | https://github.com/CouchPotato/CouchPotatoServer                                          |               |           | 
| 143 | Koel                    | GitHub archive                                 | 3.7.2                                        | https://github.com/phanan/koel/releases                                                   |               | 6.12      | 
| 144 | Sonarr                  | APT (official)<br>ARMv8: tar (official)        |                                              | http://apt.sonarr.tv/dists/develop/<br>http://download.sonarr.tv/v2/develop/mono/         |               | 6.18      | 
| 145 | Radarr | tarball | latest | https://api.github.com/repos/Radarr/Radarr/releases/latest | web UI updater | 3.34 |
| 146 | Tautulli                | Git clone                                      | master                                       | https://github.com/Tautulli/Tautulli                                                      |               | 6.33      | 
| 147 | Jackett                 | tar (official)                                 | latest                                       | https://api.github.com/repos/Jackett/Jackett/releases/latest                              |               | 6.27      | 
| 148 | myMPD                   | GitHub installer                               | master                                  | https://github.com/jcorporation/myMPD                                                     |               | 6.25      | 
| 149 | NZBget                  | Installer (official)                           |                                              |                                                                                           |               | 6.12      | 
| 150 | Mono                    |                                                |                                              |                                                                                           |               |           | 
| 151 | Nvidia                  |                                                |                                              |                                                                                           |               |           | 
| 152 | Avahi-Daemon            |                                                |                                              |                                                                                           |               |           | 
| 153 | OctoPrint               | Git clone                                      |                                              | https://github.com/OctoPrint/OctoPrint                                                    |               | 6.33      | 
| 154 | Roon Server             |                                                |                                              |                                                                                           |               | 6.12      | 
| 155 | HTPC Manager            |                                                |                                              |                                                                                           |               |           | 
| 156 | Steam                   |                                                |                                              |                                                                                           |               |           | 
| 157 | Home Assistant          | pip                                            |                                              |                                                                                           |               | 6.27      | 
| 157 | HA Python version       |                                                | 3.8.6                                   | https://www.python.org/downloads/                                                         |               |           | 
| 158 | Minio                   |                                                |                                              |                                                                                           |               |           | 
| 159 | Allo                    | dietpi.com archive                             | 13.2                                    |                                                                                           |               | 6.29      | 
| 160 | Allo update             | dietpi.com archive                             | 13.2                                    |                                                                                           |               | 6.29      | 
| 161 | FuguHub                 |                                                |                                              |                                                                                           |               |           | 
| 162 | Docker | Installer/APT (official) | | https://download.docker.com/linux/debian/dists/ | |  |
| 163 | GMediaRender            | Own build                                      | 0.0.8                                   | https://github.com/hzeller/gmrender-resurrect/releases                                    |               | 6.27      | 
| 164 | Nukkit                  |                                                |                                              |                                                                                           |               |           | 
| 165 | Gitea                   | Binary (official)                              | latest                                          | https://api.github.com/repos/go-gitea/gitea/releases/latest                               |               | 6.25      | 
| 166 | PI-SPC                  |                                                |                                              |                                                                                           |               | 6.8       | 
| 167 | Raspotify               |                                                |                                              |                                                                                           |               |           | 
| 168 | Coturn                  | APT                                            |                                              |                                                                                           |               |           | 
| 168 | Nextcloud Talk          | Nextcloud store                                |                                              | apps.nextcloud.com                                                                        |               |           | 
| 169 | Google AIY              |                                                |                                              |                                                                                           |               |           | 
| 170 | UnRAR                   |                                                |                                              |                                                                                           |               |           | 
| 171 | DietPi-NordVPN          | DietPi internal                                |                                              |                                                                                           |               |           | 
| 172 | WireGuard               | APT (Bullseye repo)                            |                                              |                                                                                           |               |           | 
| 173 | LXQt                    | APT                                            |                                         |                                                                                           |               |           |
| 174 | GIMP                    | APT                                            |                                         |                                                                                           |               |           |
| 175 | XFCE4 Power             | APT                                            |                                         |                                                                                           |               |           |
| 176 | Mycroft AI              | Git clone                                      | master                                  | https://github.com/MycroftAI/mycroft-core.git                                             |               |           |
| 177 | Firefox Sync Server     | tar (official)                                 | master                                  | https://github.com/mozilla-services/syncserver/archive/master.tar.gz                                                 |               |           |
| 178 | Jellyfin                | APT (official)                                 |                                         | https://repo.jellyfin.org/debian/                                                         |               |           |
| 179 | Komga                   | jar                                            | latest                                  | https://github.com/gotson/komga/releases                                                  |               |           |
| 180 | Bazarr | Git clone | master | https://github.com/morpheus65535/bazarr.git | | |
| 181 | PaperMC | jar | latest | https://papermc.io/ci/ | | |
| 182 | Unbound | APT | | | | |
| 183 | Bitwarden_RS | tarball | latest | https://api.github.com/repos/dani-garcia/bitwarden_rs/releases/latest | | |