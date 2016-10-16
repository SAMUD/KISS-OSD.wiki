Uncomment a commented line to activate it | Remove the // at the beginning of the line



###Video system 
`#define PAL`   
`#define NTSC`     
Uncomment the appropriate line for the video system you are using. Only one uncommented line is allowed.
If you are unsure about your video system just use PAL (mostly Europe) and change to NTSC if there are problems.    
   

###Pilotname
`const char Pilotname[]="****";`   
Replace **** by the name you want to have displayed on the OSD   


###MAX7456 Charset
`#define USE_MAX7456_ASCII`   
`#define USE_MAX7456_MAXIM`   
Change it if you get useless signs. Only one uncommented allowed.
Also please contact me if you need to change this setting.


###Motor magnepole count | _KISS 24A feature_ | _Availaible in OSD-menu_ 
`#define MAGNETPOLECOUNT 14`   
This is used to calculate and Display the right RPMs. For ~2205 motors this is usually 14. Write 2 for displaying the ERPMs of your ESCs


###Filter for ESC datas | _KISS 24A feature_ | _Availaible in OSD-menu_ 
`#define ESC_FILTER 10`   
0= no filter and 20 = very high filter   

###reduced mode channel config | _Availaible in OSD-menu_ 
`#define RED_MODE_AUX_CHAN 4`   
Select which channel from Aux1 to Aux4 from the Kiss FC is used for changing the display modes. Put 0 if you don't want different display modes.   
Channel > 500                --> reduced mode 2  
Channel between -500 and 500 --> normal mode   
Channel >-500                --> reduced mode 1   


###Displayed datas in normal mode | reduced mode | reduced mode 2
**WARNING:** If you turn off `DISPLAY_LIPO_VOLTAGE` or `DISPLAY_MA_CONSUMPTION` you won't be warned on Low Voltage or Capacity alarm. However, the stage2 alarms will still be displayed.   
Simply comment or uncomment the line (//) to disactivate or activate the option    
`#define DISPLAY_RC_THROTTLE`    
`#define DISPLAY_COMB_CURRENT`      _KISS 24A feature_   
`#define DISPLAY_LIPO_VOLTAGE`     
`#define DISPLAY_MA_CONSUMPTION`    _KISS 24A feature_   
`#define DISPLAY_ESC_KRPM`          _KISS 24A feature_   
`#define DISPLAY_ESC_CURRENT`       _KISS 24A feature_   
`#define DISPLAY_ESC_TEMPERATURE`   _KISS 24A feature_   
`#define DISPLAY_PILOTNAME`   
`#define DISPLAY_TIMER`   
`#define DISPLAY_ANGLE`   

###Margin left and right for the last line | _Availaible in OSD-menu_ 
`const uint8_t marginLastRow=3;`    
In my Predator V2 googles I was unable to read the values written in the edges of the screen. With this the last Row can be pushed in the middle.   
Max allowed value is 3 when using the Timer.


###Voltage settings | _Availaible in OSD-menu_ 
Voltages are converted like this: 11,23V --> 1123V  
`const uint16_t LowVoltage3s=1050;`   
`const uint16_t LowVoltage4s=1410;`   
Low voltage alarm for the 3s | 4s batteries at 10,5V | 14,1V. When the voltage goes under this setting the voltage in the OSD will blink.  
`const uint16_t SeparationVoltage3s4s=1370;` 
The voltage at which the OSD will make the separation between a plugged in 3s and 4s battery. Before Arming, please check that the right voltage has been detected.   
`const uint16_t hysteresis=30;`   
hysteresis for the voltage-alarm (Alarm will turn off if voltage goes higher than LowVoltage+hysteresis)  
`const uint16_t MinimalCellVoltage2nd=320;`   
When the per cell voltage goes under the setted value for some time and the Voltage is smaller than the Alarm voltage setted above there will be a big message displayed in the middle of the screen.
Please pay attention that a per cell voltage smaller than 3.3V can harm Lipo-batteries.   
`const int8_t VoltageOffset=-10;`   
This will apply a general voltage offset for all voltage measurements.   
`const char threeSBatteryDetected[]="3s bat - crit@ 10.5V";`     
`const char fourSBatteryDetected[]=" 4s bat - crit@ 14.1V ";`    
The text message which is displayed when the battery has been detected.   

###Capacity settings | _KISS 24A feature_ | _Availaible in OSD-menu_ 
`const uint16_t CapacityThreshold=1050;`    
When this threshold is reached, the capacity will start to blink.
`const uint16_t CapacityThreshold2ndStage=1200;`   
When exceeding this value, there will be a text message displayed in the middle of the screen.  
 
  




