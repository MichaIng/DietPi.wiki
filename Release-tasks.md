### Release tasks (WIP)
#### Before merging into master
- [ ] Verify version strings
  - https://raw.githubusercontent.com/MichaIng/DietPi/master/dietpi/server_version-6
  - Defaults: https://github.com/MichaIng/DietPi/blob/master/dietpi/func/dietpi-globals
- [ ] Update CHANGELOG.md: Release date + Known/Outstanding Issues + file changes link
#### After merging into master
- [ ] Update dietpi.com update mirror
  ```
  wget https://github.com/MichaIng/DietPi/archive/master.zip -O /var/www/downloads/dietpi-update_mirror/master/DietPi-master.zip
  wget https://raw.githubusercontent.com/MichaIng/DietPi/master/dietpi/pre-patch_file -O /var/www/downloads/dietpi-update_mirror/master/pre-patch_file
  wget https://raw.githubusercontent.com/MichaIng/DietPi/dev/dietpi/server_version-6 -O /var/www/downloads/dietpi-update_mirror/master/server_version-6
  wget https://raw.githubusercontent.com/MichaIng/DietPi/master/CHANGELOG.txt -O /var/www/downloads/dietpi-update_mirror/master/CHANGELOG.txt
  ```