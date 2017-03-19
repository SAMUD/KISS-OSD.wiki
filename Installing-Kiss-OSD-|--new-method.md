### Preparing your PC for the first time
* [Download](https://www.arduino.cc/en/Main/OldSoftwareReleases) and install Arduino 1.0.5
 * I also tested it with Arduino 1.8.1. Except some warnings it should also compile and upload the Sketch.
* [Download](https://github.com/SAMUD/KISS-OSD/releases) the latest release:
   * Download the `Source code.zip`
* Extract the downloaded Kiss_OSD folder and copy the `MAX7456` and `EEPROMEx` folder found in `KISS-OSD\Libraries` to your Arduino `libraries` folder
   * Usually somewhere like `C:\Program Files (x86)\Arduino\libraries\MAX7456` and `C:\Program Files (x86)\Arduino\libraries\EEPROMEx` on a Windows machine.

| MinimOSD | FTDI |   
|:--------:|------|   
|    GND   | GND  |   
|    5V    | 5V   |   
|    RX    | TX   |   
|    TX    | RX   |   
|    DTR   | DTR  |   

### Preparing the OSD for the first time
###### This is only needed if you want to update the font or it is the first time flashing SAMUD OSD on this piece of hardware  
* You will need:
 * FTDI-Adapter like [this](http://flyduino.net/USB-UART-Adapter-fuer-Autoquad-und-Multiwii) one  
 * an MicroMinim OSD [(link)](http://flyduino.net/Micro-MinimOSD-KissFC-OSD-FW-preflashed-PAL) or a Piggy OSD  
 * some cables to connect both   
* Connect the FTDI and OSD like this:   
| MinimOSD | FTDI |   
|:--------:|------|   
|    GND   | GND  |   
|    5V    | 5V   |   
|    RX    | TX   |   
|    TX    | RX   |   
|    DTR   | DTR  |   
* Plug it in your PC
* Download the latest version of 'Start_Package' [here](http://www.mwosd.com/) and unzip the package.
* Open 'XLoader.exe' inside the unzipped folder
 * Select the right COM-Port (if there is more than one, just unplug and replug your FTDI)   
 * Select 'Duemilanove/Nano(ATmega328)' as Device
 * For the HEX-File, go into the downloaded folder and select 'FlashFont\MW_OSD.ino.hex'  
* Press Upload and wait until finished
* Unplug and replug your OSD 
* Open the folder 'FlashFont/GUI' and open the GUI.   
 * Sometimes it takes about one minute to open. Be patient.
 * If it does not open at all you don't have java installed on you PC. Go and install it
* Connect the OSD to the MWOSD-GUI through the buttons in the GUI.
  * If you are not able to connect check the COM-Port settings
* In the section `font-tools` click on `select` and select one of the fonts included in the Kiss-OSD release
   * Pay attention to the font you are using. There are different font versions for older releases and newer releases. If you downloaded an newer release than V4.5.0 you will need to use the new font file. Otherwise you will have strange symbols instead of some usefull text.
* Still in `font-tools` click on `Upload`. Wait until completed.
* Click `Disconnect` and close the GUI
* Now open Arduino and select the right Programmer and Board in `Tools`
* Still in Arduino go to `Files`, open `Examples` and then `EEPROM`. Click on `EEPROM_clear`. Compile and download it.
* You are now ready to flash Kiss OSD


###Installing or updating Kiss-OSD
* [Download](https://github.com/SAMUD/KISS-OSD/releases) the latest release:
   * Download the `Source code.zip`
* Extract the folder and open the `Kiss_OSD.ino` file in Arduino
* Select the right Programmer and Board in `Tools` in Arduino
  * Normally Arduino Uno with Atmega 328 as Board
* Change the settings at the beginning of the file to your preferences
  * Each setting is explained at the beginning of the `Kiss_OSD.ino` file or [here](https://github.com/SAMUD/KISS-OSD/wiki/OSD-Settings-explained) in the wiki
* Compile and flash it
* Go out flying and be happy :)
