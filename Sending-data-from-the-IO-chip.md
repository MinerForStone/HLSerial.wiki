# Function synopsis

`void setupDataBuffer(unsigned char size)` - Initialize or update the size of the data buffer

`void writeByte(unsigned char pos, char value)` - Write a char into the data buffer

`void writeLong(unsigned char pos, long value)` - Write a long into the data buffer

`void send()` - Send the data buffer to the USB chip

***
**`setupDataBuffer()` must be called before any data is written**
***

# Sample code

```
#include <SerialIO.h>

void setup() {
  setupDataBuffer(sizeof(long) * 3); // Allocate memory for 3 long values (12 bytes)
  Serial.begin(115200);              // Begin serial communication
}

void loop() {
  writeLong(0, value1); // Put the value of value1 at position zero (bytes 0-3)
  writeLong(1, value2); // Put the value of value2 at position one (bytes 4-7)
  writeLong(2, value3); // Put the value of value3 at position two (bytes 8-11)
  send();               // Send all written values
  delay(10);
}
```