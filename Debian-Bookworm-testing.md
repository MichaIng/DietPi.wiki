### Release information
- https://release.debian.org/ 
- https://release.debian.org/bookworm/freeze_policy.html
- https://wiki.debian.org/DebianBookworm
- https://wiki.debian.org/DebianReleases

### Tasks
- [ ] Deprecated OpenVPN settings in public VPN providers configs, to test once OpenVPN 2.6.x is pushed to Bookworm: https://github.com/MichaIng/DietPi/issues/4732#issuecomment-918611204
- [ ] Migrate deprecated OpenSSH settings: https://github.com/MichaIng/DietPi/issues/5592#issuecomment-1465199730
- [x] Add DietPi Ed25519 SSH host keys<s>, probably ECDSA when there is a Debian version with `curl` < `libssh2` supporting it but not Ed25519</s>: https://github.com/MichaIng/DietPi/commit/2ad8672
- [x] `crda` package currently missing, likely a temporary state, but needs to be monitored: https://tracker.debian.org/pkg/crda
    - Not a temporary state but removed on purpose as it became obsolete with Linux v4.15 an up: https://bugs.debian.org/1003903
        With Bookworm we hence need to place `crda` with `wireless-regdb` itself. This breaks images with older kernel. Odroid XU4 will be updated to at least Linux 5.4 until then, Sparky SBC and NanoPi M2 most likely not. We could keep up support with an own package build or the one from Bullseye, but probably it is time to stop supporting SBCs where kernel development is stalled. For NanoPi M2 there is Linux 4.4 possible and we may simply try to run the Debian installer on it. Both SBCs are EOL/"discontinued", not produced or sold anymore.
    - Done with: https://github.com/MichaIng/DietPi/commit/959c5b8
- [ ] Replace [p7zip](https://packages.debian.org/p7zip) with [7zip](https://packages.debian.org/7zip). Probably enable the same for older Debian versions with own package builds.
- [ ] Look at `kmod` update, which might affect the `dietpi-config` sound card selection: https://salsa.debian.org/md/kmod/-/commit/23cbe66
    ```
    kmod (30+20220630-2) unstable; urgency=medium

      [ Witold Baryluk ]
      * Allow USB audio devices to be the first sound device, because nowadays
        they are more common and this is what the other distributions do.

     -- Marco d'Itri <md@linux.it>  Tue, 12 Jul 2022 01:58:34 +0200
    ```
- [ ] Add support for new kernel SMB server `ksmbd` module, which has userland tools available since Bookworm (Bullseye backports): https://packages.debian.org/en/bookworm/ksmbd-tools

### Software test matrix
| ID  | Title | x86_64 | ARMv6 | ARMv7 | ARMv8 | RISC-V |
|-----|-------|-------|-------|-------|--------|--------|
| 0   | OpenSSH Client | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 1   | Samba Client | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 2   | Folding@Home | 🈯 2023-05-28 | **not supported** | **not supported** | 🈯 2023-05-28 | **not supported** |
| 3   | MC | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 4   | Vifm | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 5   | ALSA | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 6   | X.Org X server | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 7   | FFmpeg | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 8   | Java JDK | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 9   | Node.js | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 10  | iftop | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 11  | IPTraf | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 12  | Iperf | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 13  | MTR-Tiny | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 14  | nLoad | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 15  | tcpdump | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 16  | microblog.pub | 🈯 2023-04-26 | 🈯 2023-04-26 | 🈯 2023-04-26 | 🈯 2023-04-26 | 🈺 2023-04-26 (slow) |
| 17  | Git | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 18  | Emacs | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 19  | Jed | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 20  | Vim | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 21  | Vim-Tiny | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 22  | QuiteRSS | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 23  | LXDE | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 24  | MATE | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 25  | Xfce | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 26  | GNUstep | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 27  | TasmoAdmin | 🈯 2022-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2022-05-29 | 🈯 2022-05-29 | 🈯 2022-05-29 |
| 28  | TigerVNC Server | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 29  | XRDP | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 30  | NoMachine | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | **not supported** |
| 31  | Kodi | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 32  | ympd | 🈴 2023-05-29 [libssl3](https://github.com/domoticz/domoticz/issues/5233) | 🈴 | 🈴 | 🈴 | 🈴 |
| 33  | Airsonic-Advanced | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 35  | Logitech Media Server | 🈴 perl 5.36 | 🈴 | 🈴 | 🈴 | 🈴 |
| 36  | Squeezelite | 🈯 2023-05-31| 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 |
| 37  | Shairport Sync | 🈯 2023-05-21 | 🈯 2023-05-21 | 🈯 2023-05-21 | 🈯 2023-05-21 | 🈯 2023-05-21 |
| 38  | FreshRSS | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 39  | ReadyMedia | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 40  | Ampache | 🈯 2023-05-30 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 41  | Emby Server | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 42  | Plex Media Server | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 43  | Murmur | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 44  | Transmission | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 45  | Deluge | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 46  | qBittorrent | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 47  | ownCloud | 🈴 PHP 8.x | 🈴 | 🈴 | 🈴 | 🈴 |
| 48  | Pydio | 🈯 2023-05-30 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 49  | Gogs | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈴 [see](https://github.com/gogs/gogs/releases) |
| 50  | Syncthing | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 | 🈯 2023-05-30 |
| 51  | OpenTyrian | **not supported** | 🈯 2023-05-30 | 🈯 2023-05-30 | **not supported** | **not supported** |
| 52  | Cuberite | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | **not supported** |
| 53  | MineOS | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 |
| 54  | phpBB | 🈯 2023-05-31 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 |
| 55  | WordPress | 🈯 2023-05-31 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 |
| 56  | Single File PHP Gallery | 🈯 2023-05-31 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 |
| 57  | BaiKal | 🈯 2023-05-31 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 |
| 58  | Tailscale | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 | 🈯 2023-05-31 |
| 59  | RPi Cam Web Interface | **not supported** | 🈴 2023-05-31 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) | 🈴 2023-05-31 [gpac](https://packages.debian.org/gpac) | **not supported** | **not supported** |
| 60  | WiFi Hotspot | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 61  | Tor Hotspot | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 62  | Box86 | **not supported** | **not supported** | 🈯 2023-06-01 | **not supported** | **not supported** |
| 63  | LinuxDash | 🈯 2023-06-01 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 64  | phpSysInfo | 🈯 2023-06-01 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 65  | Netdata | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 66  | RPi-Monitor | **not supported** | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | **not supported** |
| 67  | Firefox | 🈯 2023-05-29 | **not supported** | 🈯 2023-05-29 | 🈯 2023-05-29 | **not supported** |
| 68  | Remote.It | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | **not supported** |
| 69  | RPi.GPIO | **not supported** | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | **not supported** |
| 70  | WiringPi | **not supported** | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | **not supported** |
| 71  | WebIOPi | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 72  | I2C | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 73  | Fail2Ban | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 74  | InfluxDB | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 75  | LASP | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 76  | LAMP | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 77  | Grafana | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | **not supported** |
| 78  | LESP | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 79  | LEMP | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 80  | Ubooquity | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 | 🈯 2023-06-01 |
| 81  | LLSP | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 82  | LLMP | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 83  | Apache2 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 84  | Lighttpd | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 85  | Nginx | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 86  | Roon Extension Manager | 🈯 2023-06-01 | **not supported** | 🈯 2023-06-01 | 🈯 2023-06-01 | **not supported** |
| 87  | SQLite | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 88  | MariaDB | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 89  | PHP | 🈯 2023-05-29 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 90  | phpMyAdmin | 🈯 2023-06-03 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 91  | Redis | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 92  | Certbot | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 93  | Pi-hole | 🈯 2023-06-03 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 94  | ProFTPD | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 95  | vsftpd | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 96  | Samba Server | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 97  | OpenVPN | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 98  | HAProxy | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 99  | Prometheus Node Exporter | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 100 | PiJuice | **not supported** | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 101 | Logrotate | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 102 | Rsyslog | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 103 | DietPi-RAMlog | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 104 | Dropbear | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 105 | OpenSSH Server | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 106 | Lidarr | 🈯 | 🈯 | 🈯 | 🈯 | **not supported** |
| 107 | rTorrent | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 108 | Amiberry | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 109 | NFS Server | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 110 | NFS Client | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 111 | UrBackup Server | 🈯 2023-06-03 | **not supported** | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 112 | DXX-Rebirth | **not supported** | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 113 | Chromium | 🈯 2023-06-03 | **not supported** | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 114 | Nextcloud | 🈯 2023-06-03 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 115 | Webmin | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 116 | Medusa | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 117 | PiVPN | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 118 | Mopidy | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 119 | CAVA | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 120 | RealVNC Server | **not supported** | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 121 | Roon Bridge | 🈯 2023-06-03 | **not supported** | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 122 | Node-RED | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 123 | Mosquitto | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 124 | NAA Daemon | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 125 | Synapse | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 126 | AdGuard Home | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 127 | Neovim | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 128 | MPD | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 129 | O!MPD | 🈯 2023-06-03 | 🈴 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) 2023-05-30 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 130 | Python 3 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 131 | Blynk Server | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 132 | Aria2 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 133 | YaCy | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 134 | Docker Compose | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | **not supported** |
| 135 | IceCast | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 136 | motionEye | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 | 🈯 2023-06-03 |
| 137 | mjpg-streamer | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 |
| 138 | VirtualHere | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 |
| 139 | SABnzbd | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 | 🈯 2023-06-06 |
| 140 | Domoticz | 🈴 2023-06-02 [libssl3](https://github.com/domoticz/domoticz/issues/5233) | 🈴 | 🈴 | 🈴 | 🈴 |
| 142 | MicroK8s | 🈯 2022-02-11 | | | | **not supported** |
| 143 | Koel | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 |
| 144 | Sonarr | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | **not supported** |
| 145 | Radarr | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | **not supported** |
| 146 | Tautulli | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 |
| 147 | Jackett | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | **not supported** |
| 148 | myMPD | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | **not supported** |
| 149 | NZBGet | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | 🈯 2023-06-07 | **not supported** |
| 150 | Mono | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | **not supported** |
| 151 | Prowlarr | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | **not supported** |
| 152 | Avahi-Daemon | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 |
| 153 | OctoPrint | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 |
| 154 | Roon Server | 🈯 2023-06-08 | **not supported** | **not supported** | **not supported** | **not supported** |
| 155 | HTPC Manager | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 |
| 156 | Steam | 🈯 2023-06-08 | **not supported** | 🈯 2023-06-08 | **not supported** | **not supported** |
| 157 | Home Assistant | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 | 🈯 2023-06-08 |
| 158 | MinIO | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 159 | Allo GUI full | 🈯 2023-06-09 | 🈴 2023-06-09 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 |
| 160 | Allo GUI | 🈯 2023-06-09 | 🈴 2023-06-09 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 |
| 161 | FuguHub | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 162 | Docker | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 163 | GMediaRender | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 |
| 164 | Nukkit | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09  |
| 165 | Gitea | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 166 | PI-SPC | **not supported** | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 167 | Raspotify | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 168 | Nextcloud Talk | 🈯 2023-06-09 | 🈴 2023-06-09 [PHP 8.2](https://bugs.launchpad.net/raspbian/+bug/2012833) | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 |
| 169 | Google AIY | **not supported** | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 170 | UnRAR | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 |
| 171 | frp | | | | | |
| 172 | WireGuard | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 173 | LXQt | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 | 🈯 2023-05-29 |
| 174 | GIMP | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 |
| 175 | Xfce4 Power | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 |
| 176 | Mycroft AI | 🈯 | 🈯 | 🈯 | 🈯 | 🈯 |
| 178 | Jellyfin | **not supported** | 🈯 2023-06-09 | 🈯 2023-06-09 | 🈯 2023-06-09 | **not supported** |
| 179 | Komga | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 |
| 180 | Bazarr | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | **not supported** |
| 181 | PaperMC | | | | | |
| 182 | Unbound | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 |
| 183 | vaultwarden | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | **not supported** |
| 184 | Tor Relay | | | | | |
| 185 | Portainer | 🈯 | 🈯 | 🈯 | 🈯 2023-03-05 | **not supported** |
| 186 | IPFS Node | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | **not supported** |
| 187 | CUPS | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 |
| 188 | Go | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈯 2023-06-11 | 🈴 [2023-06-12](https://buildd.debian.org/status/package.php?p=golang-1.20) |
| 189 | VSCodium | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | **not supported** |
| 190 | Beets | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 |
| 191 | Snapcast Server | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 |
| 192 | Snapcast Client | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 |
| 193 | K3s | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | 🈯 2023-06-12 | [**not supported**](https://github.com/k3s-io/k3s/issues/7151) |
| 194 | PostgreSQL | 🈯 2023-06-14 | 🈯 2023-06-14 | 🈯 2023-06-14 | 🈯 2023-06-14 | 🈯 2023-06-14 |
| 195 | youtube-dl | 🈯 2023-05-17 | 🈯 2023-05-17 | 🈯 2023-05-17 | 🈯 2023-05-17 | 🈯 2023-05-17 |
| 196 | Java JRE | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 | 🈯 2023-05-28 |
| 197 | Box64 | **not supported** | **not supported** | **not supported** | 🈯 2023-06-14 | 🈯 2023-06-14 |
| 198 | File Browser | 🈯 2023-06-14 | 🈯 2023-06-14 | 🈯 2023-06-14 | 🈯 2023-06-14 | 🈯 2023-06-14 |
| 199 | Spotifyd | 🈴 2023-06-14 libssl1.1 | 🈯 2023-06-14 | 🈯 2023-06-14 | **not supported** | **not supported** |
| 200 | DietPi-Dashboard | 🈯 2022-01-03 | | | | 🈴 [see](https://github.com/ravenclaw900/DietPi-Dashboard/pull/504) |
| 201 | ZeroTier | 🈯 | 🈯 | 🈯 | 🈯 |
| 202 | Rclone | 🈯 | 🈯 | 🈯 | 🈯 |
| 203 | Readarr | 🈯 2022-07-23 | **not supported** | 🈯 2022-07-23 | 🈯 2022-07-23 |
| 204 | Navidrome | 🈯 2022-07-23 | 🈯 2022-07-23 | 🈯 2022-07-23 | 🈯 2022-07-23 |
| 205 | Homer | 🈯 | | 🈯 | 🈯 |
| 206 | OpenHAB | | | | | |
| 207 | Moonlight (CLI) | | | | | |
| 208 | Moonlight (GUI) | | | | | |
| 209 | Restic | | | | | |