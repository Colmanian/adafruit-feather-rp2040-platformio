# Blinker Demo for Adafruit Feather RP2040 with the PlatformIO IDE 
1. Hold down `boot` button on Adafruit Feather RP2040 and plug in side A via the USB-C cable
2. Install USB Driver
    - Download Zadig from zadig.akeo.ie
    - Options -> List all devices
    - Select RP2 Boot from the dropdown (or simmilar)
    - Install WinUSB driver for that device
3. Ensure the drive letter that the device is showing as on your computer matches the `upload_port` in `platformio.ini`. 
3. In PlatformIO, build and then upload
