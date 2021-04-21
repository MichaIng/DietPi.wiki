#### BEFORE merging into master
- [ ] Verify version strings
  - https://github.com/MichaIng/DietPi/blob/beta/.update/version
  - Defaults: https://github.com/MichaIng/DietPi/blob/beta/dietpi/func/dietpi-globals
- [ ] Verify CHANGELOG.txt: Release date + Known/Outstanding Issues + release PR link
  - https://github.com/MichaIng/DietPi/blob/beta/CHANGELOG.txt
#### AFTER merging into master
- [ ] Update dietpi.com update mirror
  ```
  curl -sSfL https://github.com/MichaIng/DietPi/archive/master.tar.gz -o /var/www/downloads/dietpi-update_mirror/master/DietPi-master.tar.gz
  curl -sSfL https://github.com/MichaIng/DietPi/archive/master.zip -o /var/www/downloads/dietpi-update_mirror/master/DietPi-master.zip
  curl -sSfL https://raw.githubusercontent.com/MichaIng/DietPi/master/dietpi/pre-patch_file -o /var/www/downloads/dietpi-update_mirror/master/pre-patch_file
  curl -sSfL https://raw.githubusercontent.com/MichaIng/DietPi/master/CHANGELOG.txt -o /var/www/downloads/dietpi-update_mirror/master/CHANGELOG.txt
  ```