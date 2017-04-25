# List of commands supported by sensor node.
If you are not familiar with general format please read [[Communication protocol - description]] first.

## Config group commands (prefix C)
In general those commands allow to change configuration of sensor node. Usually values delivered by this commands are preserved in eprom or other persistent storage.

### Configures precision of temperature measurements in bits
**Command**: CTR[number]  
**Argument**: single integer number  
**Returns**:  
**Example**: CTR1  
**Description**: If sensor node supports temperature measurement it might be used to specify precision of this measurement (is HW supported).  
__Remarks: It might be upgraded for more general command in future.__


## Read measurement or configuration group commands (prefix R)
Commands used to read readings from sensors, or configuration parameters. Usually node responds with Vxx command.

## Return value group commands (prefix V)
Commands which are usually response to Rxx commands. Main purpose is to read sensors or configuration values.


## Auxiliary group commands (prefix A)
Commands which doesn't fall into other categories.

## Debug group commands (prefix D)
Various commands which have no use in normal work environment, but might be useful while developing/debugging.
