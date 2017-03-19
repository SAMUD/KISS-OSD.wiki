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
* Download the latest version of `Start_Package_V*` [here](http://www.xda.mister-freeze.eu/SAMUD-OSD/) and unzip the package.
* Open `XLoader.exe` inside the unzipped folder
   * Select the right COM-Port (if there is more than one, just unplug and replug your FTDI)   
   * Select `Duemilanove/Nano(ATmega328)` as Device
   * For the HEX-File, go into the downloaded folder and select 'FlashFont\MW_OSD.ino.hex'  
* Press Upload and wait until finished. Unplug and replug the OSD.
* Open the folder `FlashFont/GUI` and open the GUI.   
   * Sometimes it takes about one minute to open. Be patient.
   * If it does not open at all you don't have java installed on you PC. Go and install it.
* Connect the OSD to the MWOSD-GUI through the buttons in the GUI. (Clicking on the COM-Port)
  * If you are not able to connect check the COM-Port settings
* In the section `font-tools` click on `select` and select one of the fonts included in the unzipped folder
* Still in section `font-tools` click on `Upload`. Wait until completed.
* Click `Disconnect` and close the GUI
* Go back to `XLoader.exe`and select the file `eeprom_clear.ino.hex`   
* Download it and wait until the green LED on the MicrominimOSD turns on and keeps on.
* You have installed the font. Now you can flash the SAMUDOSD:


### Installing or updating Kiss-OSD
* [Download](http://www.xda.mister-freeze.eu/SAMUD-OSD/) the latest release named `SAMUDOSD_PILOTNAME_V**` 
   * If you want a release with your own Pilotname, contact me in the [FB-Group](https://www.facebook.com/groups/1624296364543353/) or on [rc-heli](https://www.rc-heli.de/board/showthread.php?t=255730)
* Open XLoader , select the right Device, Com-Port and select the downloaded file
   * see above for downloading the Start_Package and using XLoader
* Click on upload
* When finished, remove your FTDI, turn on your Quad and either adapt the OSD settings or go flying.


For further updates and information I recommend to add yourself to the [FB-Group](https://www.facebook.com/groups/1624296364543353/)
