# Welcome to the [nxgipd](https://github.com/tjko/nxgipd/) wiki!

nxgipd is a monitoring daemon for UTC / GE Interlogix / Caddx alarm systems
that use the Networx NX-584 protocol


## Tested Hardware

### Alarm Panels

This program should work on all NX-series Alarm panels (NX-4, NX-6, NX-8, NX-8E, ..)
Below is list of panels that have been confirmed to work:

* NX-8  (NX-8V2)
* NX-8E (Using internal serial port, no need for NX-584)


### Firmware Versions

Known firmware versions and notes about them. Please share if you come across different firmware versions. Firmware version gets logged when nxgipd starts, but also shows up as "Interface version" when running _nxcmd_ command.

NX-8
* 1.06 - works (no major issues, except bug with receiving keystrokes from keypad in terminal mode not working)

NX8V2 with NX-584
* 2.00 - main functions work - not all keypad commands have been tested

