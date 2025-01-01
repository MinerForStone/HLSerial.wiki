# Function synopsis

`void pull()` - Read the next packet from the IO chip; blocking call

`long readLong(unsigned char pos)` - Read a long value

`char readByte(unsigned char pos)` - Read a byte value
***
**Remember to call `pull()` before trying to read any values!**
***
# Sample Code
```
#include <SerialUSB.h>

void setup() {
  Serial1.begin(115200); // Start serial communication with IO chip
  Serial.begin(115200);  // Start serial communication with PC
}

void loop() {
  pull();                      // Attempt to read data from the IO chip
  Serial.println(readLong(1)); // Print the value of the long 1 (bytes 4-7) to the serial monitor
}
``` 