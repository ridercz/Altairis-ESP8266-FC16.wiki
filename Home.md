# Altairis ESP8266-FC16 Library Reference
Everything important is in the `FC16` class, which has the following methods:

## Constructor

### FC16(int csPin, int numDevices)
Constructor. Requires pin number for the `CS` (`LOAD`) signal and number of devices (1-8). Typical number of FC-16 modules is 4 and you can chain the blocks together to make 8 module chain.

## Display properties

### int getColumnCount()
Returns number of available columns (8 * number of modules).

### void clearDisplay()
Clears entire display (turns all LEDs off).

### void setIntensity(int intensity)
Sets brightness to value from 0 (lowest) to 15 (highest).

### void shutdown(bool status)
Sets shutdown status of the display. If `true`, display is shut down, if `false`, display is turned on.

## Basic drawing

### void setLed(int row, int col, bool state)
Sets value of given LED (0, 0 is left top).

### void setColumn(int col, byte value)
Sets value of given column (starting with 0 from left). The `value` is binary mask, with the most significant bit at bottom.

### void setBitmap(const byte* bitmap)
Sets bitmap to display. Expects binary mask of length equal to value returned by `getColumnCount`. For bitmap structure see `setColumn`.

## Text scroll

### void setText(char* text)
Sets text to scroll on display.

### int getTextColumns()
Returns number of columns taken by text set by last call of `setText`.

### bool update()
Advances text scrolling animation by single step. Call repeatedly in `loop` method with appropriate pauses depending on desired scroll speed. Returns `true` when scrolling animation completes, `false` otherwise.