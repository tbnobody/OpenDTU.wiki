Once you have your OpenDTU running and connected to WLAN, you can do further updates through the web interface. Navigate to **Settings** --> **Firmware upgrade** and press the browse button. Select the firmware file from your local computer.

You'll find the firmware file (after a successful build process) under `.pio/build/generic/firmware.bin`.

If you've installed a pre-compiled firmware in the past (a firmware file which contained `opendtu-generic*.factory.bin` in it's filename) you can choose the appropriate binary without the suffix `.factory`.

You can find your currently installed binary file in `Info` --> `System` --> `PIO Environment`

After the successful upload, the OpenDTU immediately restarts into the new firmware.