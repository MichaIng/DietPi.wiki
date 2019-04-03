### Download base image
- Debian netboot/mini.iso: https://deb.debian.org/debian/dists/stretch/main/installer-amd64/current/images/netboot/mini.iso

### Flash and boot
- Flash the image onto a USB flash drive, using e.g. [Rufus](https://rufus.ie/) or [Etcher](https://www.balena.io/etcher/).
- Plug the USB flash drive into the target system and boot it (from USB drive).

### Debian installer
- `Advanced options` > `Expert install`
- When the installer menu shows up, unplug the USB flash drive and in case any other external drive. This is required to allow the installer detecting the main internal drive as `SCSI1`/`sda`.
- `Choose language` > `Englisch` > `United Kingdom` > `en_GB.UTF-8` > `continue` (select NO additional locales)
- `Configure the keyboard` > `British English`
- `Detect network hardware`
- In case: **De**select any `Modules to load` as we don't require them.
- `Configure the network` > In case select correct network adapter and enter WiFi credentials > `Yes` (auto-configure)
- `Hostname: DietPi`
- `Domain name: <leave empty>`
- APT mirror: Just use one near to your location or `deb.debian.org`. It will be overwritten anyway by DietPi-PREP, as actually most other settings as well 😉.
- Debian version to install: `stretch - stable`
- `Download installer components`: **de**select everything > `continue`
- `Set up users` > Enable shadow passwords? `Yes` > Allow root login? `Yes` > password: `dietpi`
- Create a normal user account now? **`No`**
- `Configure the clock` > Use NTP? `Yes` > leave default mirror `0.debian.pool.ntp.org` > time zone: `UTC`
- `Detect disks` > In case: **De**select any `Modules to load` > `Partition discs` > `Manual` > Select the main drive (`SCSI1`/`sda`) > Create new empty partition table? `Yes` > `msdos` > Select `FREE SPACE` below the drive > `Create a new partition` > New partition size: `max` > `Primary`
- Verify: `ext4` and mount point `/` > Done setting up the partition > Finish partitioning > `No` return due to missing swap partition > `Yes` write to disk
- `Install the base system`
- Select kernel package: `linux-image-amd64`
- Select `generic` to be most compatible.
- `Configure the package manager` > `No` nonfree, contrib and especially **`No`** source repository!
- Select `security updates` and `release updates` but **NO** `backported software` for now. These will be re-added by DietPi-PREP later.
- `Select and install software` > `No` survey (user should decide this oneself later)
- **De**select all additional software.
- `Install the GRUB boot loader` > `Yes` to master boot record > to the correct drive (`/dev/sda`) > **`Not`** to the EFI removable media path.
- `Finish the installation` > set to UTC? `Yes` > `continue`

### DietPi-PREP
- After reboot, login as root:dietpi
- In case you need to configure the network first:
  - Ethernet: https://wiki.debian.org/NetworkConfiguration#Using_DHCP_to_automatically_configure_the_interface
  - WiFi: https://wiki.debian.org/WiFi/HowToUse#WPA-PSK_and_WPA2-PSK
- apt update; apt install -y ca-certificates curl dropbear-run
- Connect via SSH (IP: `ip a`) for easier copy&paste etc.
```
bash -c "$(curl -sSL https://raw.githubusercontent.com/MichaIng/DietPi/master/PREP_SYSTEM_FOR_DIETPI.sh)"
```
- Git branch: `master`
- Enter your name to be shown as image creator within DietPi banner credits.
- Enter `Debian mini.iso` as this was our base image above.
- Device: `21 : x86_64 Native PC`
- Select WLAN functionality, to be most compatible.
- Distro version: `4: Stretch`
- In case purge old kernel packages, e.g. `linux-image-4.9.0-4-amd64`, or manually remove them from `/lib/modules/` as mentioned by the last script `[ INFO ]` output as well.
- `shutdown now`

### Image file creation and packaging
- Either plug the drive onto another Linux system or boot another Linux system from USB flash drive.
- **... WIP: dietpi-image script to automatically run resize2fs, zerofree, gparted (partition resize), truncate and in case checksum + 7zpping**
- Use `zerofree -v /dev/sdx1` to reduce the final
- Create hashes, e.g. using [HashMyFiles](https://www.nirsoft.net/utils/hash_my_files.html), saving the report to `hash.txt`.
- Pack VM export file(s) + hash.txt with [7zip](https://www.7-zip.org/) for high compression rate.