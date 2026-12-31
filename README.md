# pico-jbc
Altera JBC implementation for Raspberry Pi Pico boards

This is currently working with Pico, Pico2 and CycloMod

## Notes about this port

This port has been optimized for embedded applications to minimize memory usage.  The original Altera version supported pre and post ambles to allow for JTAG chains with more than one device.  The code would copy the preamble, payload and postamble to a buffer before performing the JTAG scan.  This requires a large block of memory to hold the FPGA image.  To eliminate the need for this large buffer, the code has been modified to use the payload directly from flash by eliminating preamble and postamble support which will limit the usage to single device JTAG chains.  

Removing preamble/postamble support was the simplest fix based on the structure of the code.  The `jbi_jtag_drscan` and `jbi_jtag_irscan` functions could be modified to use each element in place to maintain preamble and postamble support without requiring the large buffer, but that remains a future feature to be implmented.

## JBC Base Address

The constant `JUF2_ADDRESS` is defined in `jbipico.h`
This constant is the physical address where the code will look for the JBC header.  This is the value that must be passed as the base address `-b` to the UF2 conversion utilities `jbcuf2.py` or `jbc2u.py`

For the Pico and Pico 2 platforms, the default is set to 0x10020000.  This provides sufficient space for the JBC player and provides as much space as possible for the JBC image.

For CycloMod, the default is set to 0x10F00000.  The provides enough space for the 16k LE Cyclone 10LP JBC image and allows for more RP2350 code space. 

## Pico / Pico 2

* Build the project to create pico_jbc.uf2
* Generate uncompressed JBC file
* Add jbc file to uf2 file (0x10020000 base address)
* drag-n-drop combined .uf2 file onto RP drive

```
python3 util/jbcuf2.py -u build/pico_jbc.uf2 -b 0x10020000 -j path-to-image.jbc -d "description" -a "PROGRAM" -o output.uf2
```

## CycloMod

* Build the project to create pico_jbc.uf2
* Generate uncompressed JBC file
* Add jbc file to uf2 file (0x10F00000 base address)
* drag-n-drop combined .uf2 file onto RP drive

```
python3 util/jbcuf2.py -u build/pico_jbc.uf2 -b 0x10F00000 -j path-to-image.jbc -d "description" -a "CONFIGURE" -o output.uf2
```

## Loading JBC file separately

Use jbc2u.py to generate a stand alone .uf2 file to load the JBC file into flash

* Use family -f 0xe48bff56 for RP2040 
* Use family -f 0xe48bff57 for RP2350 

```
python3 util/jbc2u.py -f 0xe48bff57 -b 0x10F00000 -j path-to-image.jbc -d "description" -a "CONFIGURE" -o output.uf2
```

## JBC to UF2

### -f Family

jbcuf2.py will automatically use the family from the provided .uf2 file.
Jbc2u.py requires manual setting:
 * RP2040:  0xe48bff56
 * RP2350:  0xe48bff57

### -b Base Address

This must match the `JUF2_ADDRESS` defined in jbipico.h
For using Pico and Pico2 boards as a programmer, use 0x1002000 to provide as much space as possible for FPGA JBC images.
For CycloMod, the FPGA image should fit in the top 1MB, so use 0x10F00000 to leave the rest for RP2350 and other data.

### -a Default Action

The default action allows you to specify an action to run immediately at startup.  Use "CONFIGURE" for SRAM based devices like Cyclone and "PROGRAM" for flash based devices like MAX10.

### -d Description

This is any text you want to include to identify the image

## Generating an uncompressed JBC File

JBC is the STAPL JAM Byte Code format.  Quartus can generate these files.  In order to fit within the memory constraints of a microcontroller, compression is not supported.  Instructions for generating an uncompressed JBC file can be [found here](https://www.intel.com/content/www/us/en/support/programmable/articles/000079036.html).  

To build get an uncompressed .jbc file:

 1.  Go to Device \> Device and Pin Options \> Programming Files and select the "JEDEC STAPL Format File (.jam)" checkbox, or add ```set_global_assignment -name GENERATE_JAM_FILE ON``` to your Quartus project settings
 2.  Run ```quartus_jbcc.exe -n <filename>.jam <filename>.jbc```
