### Create and prepare the VM from VirtualBox GUI
- `New` machine: Name e.g. `DietPi_VirtualBox-x86_64-Stretch`, `Linux`, `Debian (64-bit)`
- `Memory size: 1024 MB` which is default on VirtualBox and for our VMs as well. 2048 MB + GPU memory (= 2064 MB default) would be necessary to avoid swapfile auto-creation, but as far as I read, using a swapfile on guest as well (beside host), is not uncommon, as guest swap system is able to decide what to swap and what not more effectively.
- `Create a virtual hard disk now` => `Create`
- `File size: 8 GB` as default, or adjust as desired. It is anyway just an upper limit in combination with dynamic allocation and can be increased afterwards.
- `VMDK` disk format for better compatibility
- `Dynamically allocated` to reduce initial disk size. For best performance it could be beneficial to choose _Fixed size_ on end machine, but especially when sharing the image through the web, needing to pack/unpack the the whole disc size, this is not recommended. => `Create`
- Select the new machine and `Settings` > `System` > `Motherboard`
- `Deselect Floppy`, who needs this?
- `Pointing device: PS/2 Mouse`, which allows disabling USB
- Chipset: `ICH9`, the modern one, supporting USB2+3, I never had issues with it
- Switch to `Acceleration` and assure `VT-x/AMD-V + Nested Paging` is enabled.
- `Display` > `Visplay Memory: 16 MB`, as default for initial headless server.
- Disable `Audio` <s>and `USB`</s> (https://github.com/Fourdee/DietPi/issues/2093#issuecomment-423964511) as default.
- `Network` > `Attached to: Bridged Adapter` to allow local SSH, `Advanced` > `Adapter Type: virtio-net`, for best performance.

### Download base image
- Debian netboot/mini.iso: https://deb.debian.org/debian/dists/stretch/main/installer-amd64/current/images/netboot/mini.iso

### Mount image to machine
- Mount just as `optical disk` to existing optical drive.
- Start VM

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
- Select and install software: `No` virtualbox-guest extension, `No` survey (user should decide this by oneself later)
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
- On VirtualBox you might want to remove your default Bridged Network host adapter. For this, close VirtualBox, open `DietPi_VirtualBox-x86_64-Stretch.vbox` (and to be sure as well `DietPi_VirtualBox-x86_64-Stretch.vbox-prev`) and change the similar line to `<BridgedInterface name="eth0"/>`. As there is no way to keep the bridged networking setting without saving a certain interface name as well, and `eth0` is at least the most general one that will fit for most Linux hosts. All others will face an error message and the option to adjust the interface to an available one. No bid deal, no better way to handle this. After editing the files, you MUST NOT open the VMs settings any more, otherwise it will insert your available interface again. Directly open the top menu to export the appliance first.
- Export the whole appliance with OVF 1.0 format for compatibility reasons
- Create hashes, e.g. using [HashMyFiles](https://www.nirsoft.net/utils/hash_my_files.html), saving the report to `hash.txt`.
- Pack VM export file(s) + hash.txt with [7zip](https://www.7-zip.org/) for high compression rate.