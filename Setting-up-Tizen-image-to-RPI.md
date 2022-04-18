
# Flash an image to RPI

This topic describes how to flash Tizen on SD card with or without IoT Setup Manager and setting up Raspberry Pi 3 or 4.

### Downloading Image Files

1. Download Tizen images
    1) Boot Imges
        - RPI 4: [Link]
        - RPI 3: [Link]
    2) Platform Images
        - Headed Image: 
        - Headless Image:

2. Download Plugin
Plugin needs to be installed to use Wifi.
Please visit to the link below and download Raspberry Pi 3/4(6.5) Plugin.

![image](https://user-images.githubusercontent.com/14328614/163745724-758f756f-c9a9-414f-8be4-32fe7ace82a7.png)

Unzip the download file and copy .....

### Flashing SD card using IoT Setup Manager

1. Connect Micro SD card to computer

> If you have Tizen installed SD card, you don't need to format again.

2. Start IoTSetup Manager
    - Windows, go to Start Menu > Programs > Tizen Studio > Tools > IoT Setup Manager.
    - Ubuntu, go to Dash (equivalent to Start Menu) > Applications > IoT Setup Manager.


3. Create and Set IoT Profile
Create a new profile with a proper name, target and path like above.
    - Profile name: The name of a profile.
    - Target: RPI version and a type if there is a screen. (e.g. RPI 4 using display: RPI4_HEADED )
    - Boot image: Boot image you downloaded
    - Platform image: Platform image you downloaded.
    - RPM bundles: Directory where you downloaded and located plugin.
    - Wifi: Wifi setup information. (Wifi can be setup later, too.)
    - Ethernet: Ethernet information in case you want to set.
      - IP: 192.168.1.11
      - Gateway: 192.168.1.2
      - Subnet: 255.255.255.0
      - Primary DNS Server: 127.0.0.1

4. Flash Tizen Image
    - Select the profile you created.
    - Select the appropriate SD Card from the drop-down list (e.g., `/dev/sdx` on Ubuntu and `F:` on Windows).
    - Click Burn to burn Tizen to your SD Card

5. Put SD card to Raspberry PI
    - Put SD card to Raspberry PI (Micro SD card slot) and turn on Raspberry PI.