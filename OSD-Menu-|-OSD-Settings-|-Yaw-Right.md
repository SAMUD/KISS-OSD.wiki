## Page 1 - Voltage Settings
`Voltage 1st`  This is the voltage for the first voltage alarm in V/cell. (Voltage in the OSD will blink)    
`Voltage 2nd`  This is the voltage for the second voltage alarm in V/cell. (Big text-message in the middle of the screen) 
* Notice: Voltages below 3.3V may harm Lipo-batteries. The voltage after the flight shoulb be at about 3.7V / cell   
 
`V-Alarm on/off`  Turn on or off the Voltage alarm    
`Voltage Offset`  Add an offset to all voltages used in the OSD. Usefull if your KissFC is not 100% accurate.    
`Volt ALARM Hyst`  Hysteresis for the Voltage alarm. If one of the two voltage alarms kicks in, the voltage has to raise above Voltage 1st+Volt ALARM Hyst or Voltage 2nd+Volt ALARM Hyst to stop.   

## Page 2 - Capacity Settings
`Capacity in mah`  Set the total capacity of your battery    
`1st warn at % used`  Set at how much percent of the whole capacity you want to be warned (Capacity will blink)    
`2nd warn at % used`  Set at how much percent of the whole capacity you want to be warned (Big text message)  
* Notice: Normally you should never use more than 80% of a Lipo-Battery    
     
`Stb Current @5V`  Set here the stb current of your quad. (Vtx + FC + OSD + Cam + LEDs + ...)
 * This feature is currently not used anymore.

## Page 3,4,5 - Selected information on the main-screen
Here you can select what you want to see on the main screen in each of the three Modes. The modes can be changed with Channel 5-8. To select which channel changes the Mode go to Page 6.   

You can also select If you want to see Throttle or one of the available Aux-channels in the OSD (RSSI for example). To change which channel you want to Display, go on Page 6.

## Page 6 - Various
`Margin Last Row`  In my Predator V2 googles I was unable to read the values written in the edges of the screen. With this the last Row can be pushed in the middle. Max allowed value is 3 when using the Timer.      
`Magnetpolecount Motor`  This is used to calculate and Display the right RPMs. For ~2205 motors this is usually 14. Write 2 for displaying the ERPMs of your ESCs.
* Hint: If you don't know how much poles your motor has, you can also count the magnets inside of the motor. The value is always a pair number.

`ESC-Filter`  0= no filter and 20 = very high filter.        
`Mode Aux Channel`  Select which channel from Aux1 to Aux4 from the Kiss FC is used for changing the display modes. Put 0 if you don't want different display modes.   
Channel > 500                --> mode 2  
Channel between -500 and 500 --> mode 1   
Channel >-500                --> mode 3       

`Screen offset`  If the OSD is not centered on the Video-Signal, use this to center it.     
`Alt-Mode`  If your googles are cutting the first or last row and you can't get them both at the same time on the screen try to change this to 0. Exit the menu and reboot the OSD to apply changes.     
`Name`  Change your Pilotname    
 


   
 
   














  




