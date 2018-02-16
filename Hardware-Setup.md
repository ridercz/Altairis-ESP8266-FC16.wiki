FC16 pin | ESP8266 Pin   | NodeMCU/Wemos D1 pin
---------|---------------|---------------------
VCC      | 5V            | 5V
GND      | GND           | GND
DIN      | GPIO13 (MOSI) | D7
CS       | GPIO15 (SS)   | D8
CLK      | GPIO14 (SCK)  | D5

Please note that the LEDs need quite hight current, especially for multiple daisy-chained displays. Use separate power supply in such cases. Don't power the displays from the `3V3` pin, you'll likely overload the regulator.