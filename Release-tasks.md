#### BEFORE merging into master
- [ ] Verify version strings
  - https://github.com/MichaIng/DietPi/blob/beta/dietpi/server_version-6
  - https://github.com/MichaIng/DietPi/blob/beta/.update/version
  - Defaults: https://github.com/MichaIng/DietPi/blob/beta/dietpi/func/dietpi-globals
- [ ] Verify CHANGELOG.txt: Release date + Known/Outstanding Issues + release PR link
  - https://github.com/MichaIng/DietPi/blob/beta/CHANGELOG.txt
#### AFTER merging into master
- [ ] Update dietpi.com update mirror
  ```
  wget https://github.com/MichaIng/DietPi/archive/master.tar.gz -O /var/www/downloads/dietpi-update_mirror/master/DietPi-master.tar.gz
  wget https://github.com/MichaIng/DietPi/archive/master.zip -O /var/www/downloads/dietpi-update_mirror/master/DietPi-master.zip
  wget https://raw.githubusercontent.com/MichaIng/DietPi/master/dietpi/pre-patch_file -O /var/www/downloads/dietpi-update_mirror/master/pre-patch_file
  wget https://raw.githubusercontent.com/MichaIng/DietPi/master/dietpi/server_version-6 -O /var/www/downloads/dietpi-update_mirror/master/server_version-6
  wget https://raw.githubusercontent.com/MichaIng/DietPi/master/CHANGELOG.txt -O /var/www/downloads/dietpi-update_mirror/master/CHANGELOG.txt
  ```