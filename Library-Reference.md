Everything important is in the `FC16` class, which has the following methods:

## Constructor

### FC16(int csPin, int numDevices = 1)
Constructor. Requires pin number for the `CS` (`LOAD`) signal and number of devices (1-8). Typical number of FC-16 modules is 4 and you can chain the blocks together to make 8 module chain.

## Display properties

### int getColumnCount()
Returns number of available columns (8 * number of modules).

### void clearDisplay()
Clears entire display (turns all LEDs off).

### void setIntensity(int intensity)
Sets brightness to value from `0` (lowest) to `15` (highest).

### void begin()
Turn on the display.

### void end()
Turn off the display.

## Basic drawing

### void setLed(int row, int col, bool state)
Sets value of given LED (`[0, 0]` is left top).

### void setColumn(int col, byte value)
Sets value of given column (starting with `0` from left). The `value` is binary mask, with the most significant bit at bottom.

### void setBitmap(const byte* bitmap)
Sets bitmap to display. Expects binary mask of length equal to value returned by `getColumnCount`. For bitmap structure see `setColumn`.

## Text scroll

### void setText(const char* text, int deviceLeft = 0, int deviceRight = 0)
Sets text to scroll on display. All standard 7-bit ASCII characters and a few special ones (inspired by the [CP437](https://en.wikipedia.org/wiki/Code_page_437) code page) are supported.

If text is longer than the display, do not forget to call `update()` regularly to scroll it.

The optional `deviceLeft` and `deviceRight` arguments allows to specify on which subset of modules (indexed from left, beginning with zero) the text should be scrolled. If the `deviceRight` argument is omitted or set to `0`, the rightmost display is used.

### int getTextColumns()
Returns number of columns taken by text set by last call of `setText`.

### bool update()
Advances text scrolling animation by single step. Call repeatedly in `loop` method with appropriate pauses depending on desired scroll speed. Returns `true` when scrolling animation completes, `false` otherwise.

## Clock display

### void setClock(byte part1, byte part2, byte part3, int offset = 0, showDots = 0)
Method optimized for displaying time information (`hh:mm:ss` or `mm:ss:ff`) on single 4-module display. The first two parts are displayed in big 4x8 font. The last part (`ss` or `ff`, depending on use) is displayed using smaller 3x6 font to fit to 32x8 bitmap. 
The optional `offset` argument allows to offset the display by given number of columns.
The optional `showDots` argument controls if the `:` characters are displayed or not.
