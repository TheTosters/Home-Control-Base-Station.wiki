# List of commands supported by sensor node.
If you are not familiar with general format please read [[Communication protocol - description]] first. Type is defined as one of:
* QSR - Query-Set-Response. This mean:
  * if command is send without any arguments it's query. As a response you will get this same command with value related to it. (this of this as a getter)
  * if command is send with argument, then it's request to set this value. As a response command with newly set value is send.
* Q - just query, as a response you will get different command then send, for example: if you send RTH you will get VTH.
* QR - query and response is the same command. For example: if you send CTP as a response you will get CTP30.

## Config group commands (prefix C)
In general those commands allow to change configuration of sensor node. Usually values delivered by this commands are preserved in eprom or other persistent storage.

### Configures precision of temperature measurements in bits
*Command[QRS]*: CTR[number]  
*Argument*: single integer number  
*Example*: CTR1  
*Description*: If sensor node supports temperature measurement it might be used to specify precision of this measurement (is HW supported).  
__Remarks: It might be upgraded for more general command in future.__

### Configures Temperature reading period
*Command[QRS]*: CTP[number]  
*Argument*: single integer number - delay in seconds  
*Example*: CTP30  
*Description*: If sensor node supports temperature measurement this command query/set delay between measurements. Value is get/set in seconds.
__Remarks: It might be upgraded for more general command in future.__

### Configures blinker period
*Command[QR]*: CBP[number]  
*Argument*: single integer number - delay in seconds  
*Example*: CBP30  
*Description*: Value in seconds between LED blink on sensor board.  
__Remarks: It might be upgraded in future to change blinker time (or disable), type of command might change to QSR.__

### Configures power period
*Command[QRS]*: CPP[number]  
*Argument*: single integer number - in seconds  
*Example*: CPP2  
*Description*: Used to configure delays in seconds between measurements of power source voltage.  

### Configure system time
*Command[QRS]*: CST[numbers]  
*Argument*: single integer number - in milli seconds  
*Example*: CST1493127263  
*Description*: Used to configure internal time of sensor node, this is epoc milliseconds.  

### Configure System Capabilities
*Command[QR]*: CSC[number]  
*Argument*: [numbers] - capabilities encoded as a bit fields.  
*Example*: CSC1,100  
*Description*: Used to check capabilities of sensor node. Each capability uses one bit in returned number. List of possible capabilities are:  
* 0x1 - temperature measurement (see RTH command)
* 0x100 - power source voltage level measurement

### Configure Node Name
*Command[QRS]*: CNN[string]  
*Argument*: [string] - name of node which will be presented in BTLE/base up to 12 characters  
*Example*: CSC"HM-Node"  
*Description*: Used to set name of node which will be presented over communication layer.  

## Configure Saving Mode
*Command[QSR]*: CSM[number]  
*Argument*: [number] - indicates type power saving  
*Example*: CSM1  
*Description*: Configure one of power management factors, it allows software to put hardware into deep sleep or use other techniques to limit power usage, valid values are:  
* 0 - low - none or very limited power saving, usually when stable/unlimited power source is available.
* 1 - medium
* 2 - high - might affect BTLE communication or sensor availability. Recommended only for battery power supply and rare need to wakeup node.

### Configure Saving Activity
*Command[S]*: CSA[number]  
*Argument*: [number] - in seconds  
*Example*: CSA1  
*Description*: Configure one of power management factors, meaningful only when CSM=2. Used to configure system Watch Dog to keep node in CSM=1 state after last character received from serial communication (BTLE). When seconds count goes to zero, power management mode will be switched to CSM=2.

### Configures output GPIO state
*Command[QRS]*: COD[series of numbers]  
*Argument*: series of numbers: gpio index, gpio state  
*Example*: COD0,0  
*Description*: Sets default state for GPIO output pins. Amount of available indexes is Hardware specific. There can be two states set 0-low, 1-high. This mean that after reset sensor node will set requested state on proper pin. For example COD0,1 instructs node to set first GPIO to state high, from this moment this is default state for this GPIO.


## Read measurement group commands (prefix R)
Commands used to read values from sensors. Usually node responds with Vxx command.

### Request Temperature History
*Command[Q]*: RTH[number] or RTH  
*Argument*: 
* [number] - if given then number of historical data to retrieve
* [none] - request to do measurement right now, include it into history, and return it's value  

*Example*: RTH1  
*Description*: This command works in two modes. Sensor node do measurements periodically (see CTP command) and stores it in RAM. If RTH+number is send, then as a result series of data will be returned. Those will be historical data (amount of them is HW specific). This execution doesn't affect actual measurements plan. However if you want to force measurement right now, send command without any number. This will execute measurement right now, add this value to historical data, and return it immediately. As a response to this command VTH command will be returned. 

### Request Power History
*Command[Q]*: RPH[number] or RTH  
*Argument*: 
* [number] - if given then number of historical data to retrieve
* [none] - request to do measurement right now, include it into history, and return it's value  

*Example*: RPH1  
*Description*: This command works in two modes. Sensor node do measurements periodically (see CPP command) and stores it in RAM. If RPH+number is send, then as a result series of data will be returned. Those will be historical data (amount of them is HW specific). This execution doesn't affect actual measurements plan. However if you want to force measurement right now, send command without any number. This will execute measurement right now, add this value to historical data, and return it immediately. As a response to this command VPH command will be returned. 

## Return value group commands (prefix V)
Commands which are usually response to Rxx commands. Main purpose is to read sensors or configuration values.

### Deliver temperature history
*Command[R]*: VTM[series of sequences]  
*Argument*: [series of sequences] - one or several sequences in format (timestamp,temperature)  
*Example*: VTM(1,25.87)  
*Description*: Response to command RTH, it returns values measured by temperature sensor. Format of data is series of number sequences (timestamp1,temperature1),(timestamp2,temperature2)... Order of timestamps is ascending, so first one is the newest measurement, next one was older, and older, and older. Timestamp is calculated from current time and it's given in seconds, so reading (24,21.1) means that 24 seconds ago measured temperature was 21.1 deg C. Because timestamp is calculated from last measurement result VTM(14,25.81)(25,25.75)(25,25.81) means: 14 seconds ago temperature was 25.81, 14+25 seconds ago temperature was 25.75, and 14+25+25 seconds ago temperature was 25.81. Amount of historical data returned by this value depends on argument of RTH command, and internal buffer of sensor node.

### Deliver power history
*Command[R]*: VPM[series of sequences]  
*Argument*: [series of sequences] - one or several sequences in format (timestamp,voltage)  
*Example*: VPM(1,25.87)  
*Description*: Response to command RPH, it returns values measured as a power supply voltage. Format of data is series of number sequences (timestamp1,power1),(timestamp2,power2)... Order of timestamps is ascending, so first one is the newest measurement, next one was older, and older, and older. Timestamp is calculated from current time and it's given in seconds, so reading (24,1.47) means that 24 seconds ago measured voltage was 1.47 deg C. Because timestamp is calculated from last measurement result VPM(14,1.81)(25,1.75)(25,1.80) means: 14 seconds ago voltage was 1.81, 14+25 seconds ago voltage was 1.75, and 14+25+25 seconds ago voltage was 1.80. Amount of historical data returned by this value depends on argument of RPH command, and internal buffer of sensor node.

## Auxiliary group commands (prefix A)
Commands which doesn't fall into other categories.

### Request temporary change of output GPIO state
*Command[QRS]*: AOS[number] or AOS[sequence of numbers]  
*Argument*: 
* sequence of numbers if format (gpio index, gpio state, duration in seconds)  
* number - index of GPIO to retrieve.

*Example*: AOS(0,1,300)  
*Description*: Request change of GPIO state to low/high for given amount of time, after this time GPIO will switch to default state (see COD command). For example AOS(0,1,300) means: set GPIO 0 to HIGH for 300 seconds. After 300 seconds GPIO will be moved to default state (which can be HIGH or LOW). If instead of sequence single number is given this command works as query, as a response you should get sequence (GPIO index, current state, duration) where duration informs you how long this state will be preserved, if duration equals zero then this is default state.

### Request Reset System
*Command[S]*: ARS[number]  
*Argument*: [number] - indicates type of reset to perform  
*Example*: ARS1  
*Description*: Request reset of sensor node, following values are acceptable:  
* 0 - warm boot - same as pressing reset button on node.
* 1 - Factory reset - set all configuration values to defaults, and restart node.

### Request Version Information
*Command[Q]*: AVI[string]  
*Argument*: [string] - information about node software version  
*Example*: AVI" 0.6.6" 
*Description*: Used to obtain software version of sensor node.  


## Debug group commands (prefix D)
Various commands which have no use in normal work environment, but might be useful while developing/debugging.
