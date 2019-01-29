### Download base image
- Debian netboot/mini.iso: https://deb.debian.org/debian/dists/stretch/main/installer-amd64/current/images/netboot/mini.iso

### Create and prepare the VM from WMware GUI
- Create new machine: Installer disc image file, select use the downloaded mini.iso
- Manually choose `Linux` + `Debian 9.x 64-bit` disc image.
- Name: `DietPi_VMware-x86_64-Stretch`
- Disk: `8G` single file (This is our default and can be adjusted afterwards.)
- Customize hardware: `1G` RAM, Network: `bridged`, select your hosts internet network adapter, remove audio, <s>USB`</s> (https://github.com/Fourdee/DietPi/issues/2093#issuecomment-423964511) and printer, to have a most clean image. Everything can be re-added/changed at any time later.

### Debian installer
- NB: The following steps can be automated, however the effort on netboot installers is too high to have any benefit over manually going through the installation for a single VM: https://www.debian.org/releases/stable/amd64/apbs01.html.en#preseed-methods
- `Advanced options` > `Expert install`
- `Language: Englisch > UK > en_GB.UTF-8` only, choose no `Additional locales`
- `Keyboard: British` as well
- Allow network auto detection
- `Hostname: DietPi`
- `Domain name: leave empty`
- APT mirror: Just use one near to you, or deb.debian.org, will be anyway overwritten by DietPi-PREP, as actually most other settings as well 😉.
- Download installer components: **de**select everything, continue
- Setup users > enable shadow passwords > allow root login > password: `dietpi`
- Do **not** create normal user account.
- Clock: Use NTP, leave default mirror 0.debian.pool.ntp.org, time zone: `Europe/London`
- `Detect disks` > `Partition discs` > `Guided - use entire disc` > select the one available disk > `All files in one partition` > delete all created partitions again > select free space > `create new partition` > `partition size: max` > `Primary`
- Verify: `ext4` and mount point `/` > Done setting up the partition > Finish partitioning > `No` return due to missing swap partition > `Yes` write to disk
- Install the base system
- Select kernel package: `linux-image-amd64`
- Select `targeted`, since no generic driver installation is required for VM
- Package manager: nonfree/contrib not necessary so far, will be anyway added by DietPi-PREP
- `No` sources!
- Select `security updates` and `release updates`, but actually on my VMs (bridged via WLAN, IPv6 available on network but not actively used) security repo mostly times out on some IPv6 connection attempt. So I deselect them. DietPi-PREP will add them but forces IPv4 as default for APT.
- Select and install software: `No` survey (user should decide this by oneself later)
- `De`select all additional software
- Install grub boot loader: `Yes` to master boot record, to only available partition, `Not` to the EFI removable media part, actually no idea why it detects EFI, as it was not selected on machine and is definitely not available afterwards...
- Finish installation > set to UTC
- Unplug (context menu on disc symbol at button, Remove disc, Force removal!) disk, to prevent reboot into installation again, before > Continue

### DietPi-PREP
- apt update; apt install -y ca-certificates curl dropbear-run
- Connect via SSH (IP: `ip a s`) for easier copy&paste etc.
```
bash -c "$(curl -sSL https://raw.githubusercontent.com/Fourdee/DietPi/master/PREP_SYSTEM_FOR_DIETPI.sh)"
```
- Deselect WLAN functionality for VMs, as they virtualise Ethernet adapters for network only.
- Purge all old kernel packages, e.g. `linux-image-4.9.0-4-amd64`, or manually remove them from `/lib/modules/`, and mentioned by the last script output as well.

### Image export and packaging
- Mount virtual drive (vmdk) to another VM or machine, use `zerofree -v /dev/sdx` to reduce final image size. In case: `apt -y install zerofree`
- Create hashes, e.g. using [HashMyFiles](https://www.nirsoft.net/utils/hash_my_files.html), saving the report to `hash.txt`.
- Pack only the VMs `.vmdk` and `.vmx` files + hash.txt with [7zip](https://www.7-zip.org/) for high compression rate.