# General Use:
Programming a Meade LX-200 ACF is not terribly difficult.  

All commands are sent to the telescope device via serial.  There are usb to rs232 connectors to interface with the telescope.   Amber will know what they are.

The best way to interface with the device is to use Python and the PySerial library.  Below is an example of a simple
telescope class that sets up a a serial connection with the telescope.  Makes sure your serial port device is correct.  Some operating systems deny access by default.

~~~~
import serial

class Telescope:

    def __init__(self, timeOut, serialPort, baud = 9600):
        self.ser = serial.Serial(
            port = serialPort,
            baudrate = baud,
            parity = serial.PARITY_NONE,
            bytesize = serial.EIGHTBITS,
            stopbits = serial.STOPBITS_ONE,
            timeout = timeOut
        )

    def startSouth(self):
        commandValStartSlew = ":Ms#"
        commandValStartSlew = str.encode(commandValStartSlew)
        self.ser.write(commandValStartSlew)
    def endSouth(self):

        commandValStopSlew = ":Qs#"#This is a command example
        commandValStopSlew = str.encode(commandValStopSlew)
        self.ser.write(commandValStopSlew)



t1 = Telescope(10, '/dev/ttyUSB0')
t1.startSouth()#Starts southern slew
#Put some delay here.
t1.endSouth()#Ends southern slew
~~~~



# Command List:
https://www.meade.com/support/LX200CommandSet.pdf
Note that not all commands are available for all Meade models.


# PySerial Resources:
https://pythonhosted.org/pyserial/
https://github.com/pyserial/pyserial

#Further Reading
For examples you can check this repo.  I wrote the code a while ago but not much has changed.  If any questions are had feel free to reach out to me at emp9173@rit.edu