# MFHelperScripts

My collection of helper scripts that I frequently need when building MF Custom devices.

## Image to header file converters
the "convert" scripts are used to convert a .png into a .h header file suitable for use with the major graphics library (tft_espi, lovyangfx, u8g2). They are all called with the name of the png as the sole argument. Output goes to stdout. Pipe it to the .h file of your choice.
example:  'python .\converrt_to_rgb565_swapped.py ..\Images\handle.png > ..\Images\handle.h

converrt_to_rgb565_swapped.py is for 16 bit images. (Note the double r, i do that to make is easily findable in my history :-) )
convert_to_8bit_indexed.py is for 8 bit
convert_to_1bit.py is for bitmaps

## Copy MF config files to MF installation
deploy.py goes in the the main directory of the project (not the custom object directory) and is used to copy device and board files to the MobiFlight runtime directory. It uses the folder name from device_platformio.ini, creating it if it doesn't exist. It will copy over the most recently built firmware files as well.
example: python .\deploy.py

## Font generation
generate_font creates a font header file useful in the major graphics libraries from a .ttf file

You can adjust the spacing (+ or -), and use --font-size with points or --target-cap-height with pixels to pick the size you need. ascii-range can be a range and/or individual characters. E.g. 32-126,176 is the basic characters 32-126 and the ,176 adds the degree symbol

example: python .\generate_font.py C:\Users\chris\Downloads\PrimaSans.ttf --target-cap-height 14 --spacing-adjust 0  --ascii-range "32-126,176" > ..\include\PrimaSans14.h

Others as I remember to add them.
Full disclosure: I used Claude code to help create these.

