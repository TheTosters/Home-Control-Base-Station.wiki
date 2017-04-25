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
**Command[QRS]**: CTR[number]  
**Argument**: single integer number  
**Example**: CTR1  
**Description**: If sensor node supports temperature measurement it might be used to specify precision of this measurement (is HW supported).  
__Remarks: It might be upgraded for more general command in future.__

### Configures Temperature reading period
**Command[QRS]**: CTP[number]  
**Argument**: single integer number - delay in seconds  
**Example**: CTP30  
**Description**: If sensor node supports temperature measurement this command query/set delay between measurements. Value is get/set in seconds.
__Remarks: It might be upgraded for more general command in future.__

### Configures blinker period
**Command[QR]**: CBP[number]  
**Argument**: single integer number - delay in seconds  
**Example**: CBP30  
**Description**: Value in seconds between LED blink on sensor board.
__Remarks: It might be upgraded in future to change blinker time (or disable), type of command might change to QSR.__


## Read measurement group commands (prefix R)
Commands used to read values from sensors. Usually node responds with Vxx command.

## Return value group commands (prefix V)
Commands which are usually response to Rxx commands. Main purpose is to read sensors or configuration values.


## Auxiliary group commands (prefix A)
Commands which doesn't fall into other categories.

## Debug group commands (prefix D)
Various commands which have no use in normal work environment, but might be useful while developing/debugging.
