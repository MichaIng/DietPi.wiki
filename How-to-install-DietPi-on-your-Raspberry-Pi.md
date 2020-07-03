## 1. Download the Raspberry disk image

Open https://dietpi.com/ and select “Download”. Various supported devices will be displayed. Download the disk image.

[select picture 096]

## 2. Unzip the disk image 

Unzip the dowloaded file. It is a _7z_ archive format so you will need to install either [7zip for Windows](https://www.7-zip.org/) or unarchiver for Mac. Once you have installed a compatible program, unzip the file, it should be roughly 600mb.

## 3. Download Etcher

There are more programs to write the image on the SD Card. We recommend installing and using [Etcher](https://etcher.io/).

## 4. Run Etcher

Once you have installed Etcher, load the program. Also, make sure you have your SD card inserted into your computer.
Locate and select the DietPi image.

[select picture 097]

Next, ensure that the SD card selected is the correct one. It will wipe the drive clean, so if you choose the wrong one, you may risk losing data.

[select picture 098]

Once you have confirmed all the details are correct, proceed to flash the SD card. This process may take a while.

## 5. Pre-configure WiFi details (optional)

If you’re using a cable connection, then you can skip this step and go to step 12.

To setup Wifi, open the SD card folder, and update next two files using a text editor of your choice:
1. open the file named `dietpi.txt`. Find `AUTO_SETUP_NET_WIFI_ENABLED` and set to value 1.
    * `AUTO_SETUP_NET_WIFI_ENABLED=1`

2. open the file `dietpi-wifi.txt` and set `aWIFI_SSID[0]` to your name of the WiFi network. Set the connection password to WiFi in the next parameter `aWIFI_KEY[0]`
Example:
    * `aWIFI_SSID[0]="My WiFi network"`
    * `aWIFI_KEY[0]="My password"`

