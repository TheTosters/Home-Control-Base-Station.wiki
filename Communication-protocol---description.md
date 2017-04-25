# General format of command

Communication over BTLE uses custom commands, format is specified as:
[preamble][CMD][arguments][\r]

where
* [preamble] - can be optional, depends of hardware implementation. It's string in form several '!' characters ended with '#' character. Current implementation of base station uses '!!!#'.
* [CMD] - Commands identifier are build with 3 capital ASCII letters. First letter describes group to which command belongs:
  * D - Debug
  * C - Configuration
  * R - Request to read measurement or configuration parameter
  * V - Value returned in response to 'R' command
  * A - Auxiliary, e.g. commands requesting some action
* [arguments] - Arguments might come in one of following form
  * number, or series of numbers comma separated, eg. 1 or 1,2,3,4
  * sequence of numbers or series of sequences of numbers comma separated. A sequence of numbers is: several numbers comma separated closed inside parenthesis. eg. (1,2,3) or (1,2,3),(4,5,6)
  * string or series of strings comma separated. String must be ASCII compatible and inside quotation marks. eg. "test" or "test1","test2". There is no escaping, so quotation marks character is not allowed.
  * sequence of strings or series of sequences of strings comma separated. A sequence of strings is several strings comma separated in parenthesis. eg. ("test","ala") or ("one"),("two","three")
  * no arguments - command might not accept any arguments at all
* [\r] - is a single character which ends command, this ascii 10 code (\r in c language)

Numbers:
Numbers are encoded in human readable decimal format. If value is negative minus sign '-' should be given in front. If value is float type then dot '.' character is used as a separator.

# Allowed and disallowed things.
There is not allowed mixing of various types of data in sequence or in series. Here are few examples what is valid and what is not valid:

**valid**
* (1,2,3),(1,2) - there is no requirements that sequences have this same size
* (-1) - sequence can have only one element
* (1,2.0,3) - numbers can be both integer and float

**invalid**
* 1,2,"test" - mixing number and string in series
* (1,2),("test") - mixing types of sequences (number vs string)
* (1,2,3),() - empty sequence
* 1,,3 - missing element in series
* "name "octo"" - invalid character '"'

# Example commands
* !!!#RTH1
* !!!#AOS1,0,1220
