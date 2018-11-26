The 7.5 inch wall-ink device includes the [[circuit board]], the [[case]], the [[E-ink display]], and a few battery clips and screws to hold everything together.

There is also some support for the 4.2" 400x300 pixel Waveshare display. The wall-ink-server can handle the 400x300 resolution, as can the firmware.  Some server plugins can also handle almost any size display, but the firmware may require some modification.  The general scheduler plugins only have included layouts for 640x384 and 400x300 displays.  There are no included 3d case designs for any screen size other than the 7.5" display.

# Building the device
It may be in your best interest to build a [[development board prototype]] before going to all the effort of building a full wall-ink device.  This will allow you to test all of the software and do a proof of concept exercise before building the full device.
<img src="https://i.imgur.com/OLuOBQk.png" width="400">

## Printed Circuit board
<img src="https://i.imgur.com/NRoH0lM.png" width="500">

The circuit board houses the esp8266 and it's supporting circuit.  The electronics to drive the display are on a separate board sourced from Waveshare.  There is a notch in the PCB for the 1000uF capacitor so it will fit in the case.  See the [parts list](https://github.com/caedm/wall-ink/wiki/Partslist) for full details of each part on the board.

### Fabricating the PCB
* Download the file "outputs.zip" gerber file from the [http://github/caedm/wall-ink] electronics folder and do NOT unzip it.  Upload this zip file to your favorite PCB manufacturer to have the boards made.  The Eagle PCB files are also available in the electronics folder if you want to make any changes to the board and create your own gerber files.
* At the PCB manufacturer website, When asked for a "gerber file", upload the entire "outputs.zip" file.  When ordering from a manufacturer such as JLCPCB, use the defaults as seen below.  If available, make sure that the "gerber viewer" shows a circuit board that matches closely the images below.

<img src="https://i.imgur.com/FAiOSuN.png" width="500">

*
