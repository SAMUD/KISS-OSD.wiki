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


###Motor magnepole count | _KISS 24A feature_ | _Only Availaible in OSD-menu_ 
`#define MAGNETPOLECOUNT 14`   
This is used to calculate and Display the right RPMs. For ~2205 motors this is usually 14. Write 2 for displaying the ERPMs of your ESCs


###Filter for ESC datas | _KISS 24A feature_ | _Only Availaible in OSD-menu_ 
`#define ESC_FILTER 10`   
0= no filter and 20 = very high filter   

###reduced mode channel config | _Only Availaible in OSD-menu_ 
`#define RED_MODE_AUX_CHAN 4`   
Select which channel from Aux1 to Aux4 from the Kiss FC is used for changing the display modes. Put 0 if you don't want different display modes.   
Channel > 500                --> reduced mode 2  
Channel between -500 and 500 --> normal mode   
Channel >-500                --> reduced mode 1   


###Displayed datas in normal mode | reduced mode | reduced mode 2 | _Only Availaible in OSD-menu_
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

###Margin left and right for the last line | _Only Availaible in OSD-menu_ 
`const uint8_t marginLastRow=3;`    
In my Predator V2 googles I was unable to read the values written in the edges of the screen. With this the last Row can be pushed in the middle.   
Max allowed value is 3 when using the Timer.


###Voltage settings | _Only Availaible in OSD-menu_ 
Voltages are converted like this: 11,23V --> 1123V  
`const uint16_t LowVoltage1st=350;`   
`const uint16_t LowVoltage2nd=320;`   
Low Voltage as a voltage per cell.       
`const uint8_t VoltageAlarmAllowed=1;`     
Turn on or off the Voltage alarm.        
`const uint16_t hysteresis=5;`   
hysteresis for the voltage-alarm (Alarm will turn off if voltage goes higher than LowVoltage+hysteresis)    
`const int8_t VoltageOffset=-10;`   
This will apply a general voltage offset for all voltage measurements.   

###Capacity settings | _KISS 24A feature_ | _Only Availaible in OSD-menu_ 
`const uint16_t Capacity=1050;`    
Set the capacity of your battery. Setting this to 0 disables Capacity-Alarm.
`const uint8_t Capacity1st;`   
`const uint8_t Capacity2nd;`
Set at how much percent of the battery-Capacity the alarms should start.     
`const uint16_t StandbyCurrent;`    
Here you can set the average consumption of all extra equipment plugged in in your quad.    
The setting is done in mA @5V. Internally the OSD will then calculate the consumption with the actual Battery-Voltage and add this value to the actual current and the consumed capacity.    
Example1: Kiss FC + Micro Minim OSD + Immersion HV VTX + x4rsb + Runcam + Kiss ESC 24A at idle --> 1500mA @5V    
Example2: plus aditionally 16x WS2812b LEDs and Frsky GPS v2 --> 2000mA @5V    
  




