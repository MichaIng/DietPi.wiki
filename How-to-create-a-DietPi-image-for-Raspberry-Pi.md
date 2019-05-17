### Download Raspbian Lite: https://www.raspberrypi.org/downloads/raspbian/

### Flash onto SDcard using: [dd](https://manpages.debian.org/stretch/coreutils/dd.1.en.html) (Linux), [Rufus](https://github.com/pbatard/rufus) (Windows) or [Etcher](https://github.com/balena-io/etcher) (multi platform)

### (Optional)
- Enable SSH by creating a file named `ssh` in partition 1 (beside `config.txt`).
- Edit `cmdline.txt` and `config.txt` to your needs. The latter will be overwritten by DietPi-PREP.

### Plug the SDcard into the RPi, boot and login with `pi`:`raspberry`
- The default hostname is `raspberrypi` which you can use to get the local IP for SSH: `ping raspberrypi`

### DietPi-PREP
- `sudo bash -c "$(curl -sSL https://raw.githubusercontent.com/MichaIng/DietPi/master/PREP_SYSTEM_FOR_DIETPI.sh)"`
- Git branch: `master`
- Enter your name
- Pre-image name: `Raspbian Lite`
- Device: `0 : Raspberry Pi (all models)`
- WiFi: `1 : I require WiFi`
- Distro: `4 : Stretch`
- `sudo shutdown now`

### Image creation
- Plug the SDcard into an external Linux system.
- **WIP: https://github.com/MichaIng/DietPi/pull/2693**
```
cd /tmp
wget https://raw.githubusercontent.com/MichaIng/DietPi/dietpi-image/.meta/dietpi-image -O dietpi-image
chmod +x dietpi-image
./dietpi-image <mount_dev> 2 DietPi_RPi-ARMv6-Stretch
```
- The image will be created as `/root/DietPi_RPi-ARMv6-Stretch.img` and a 7zip archive with hash file and README.md included at: `/root/DietPi_RPi-ARMv6-Stretch.7z`