# Description

<td>
<table>
  <tr>
    <td>
      <img src="./info/pictures/IMG_20240320_214157_546.jpg" width="400"/>
    </td>
    <td>
      <img src="./info/block_diagram.drawio.png" width="400"/>
    </td>
  </tr>
</table>

# Hardware version 1.0
* [Release binaries](https://github.com/LieBtrau/esp32-web-radio/releases/tag/hw_1.0.0) (gerber data, BoM, PDF schematics, PDF PCB assembly drawing)
* Online Altium viewer (schematic, PCB, 3D view, Draftsman drawing, BoM):
  * [Logic board](https://365.altium.com/files/4109E801-90D9-4754-8810-C3B9F4649D15)
  * [Front panel](https://365.altium.com/files/9F6788B9-9D0B-400C-A80F-A1CFE65F462F)
  * [Power entry module](https://365.altium.com/files/06756B94-5B1C-4D01-91C6-53AC24E7E911)
* Test reports
  * [Logic board](./hardware/testReports/TR_web-radio_1.0.0.md)
  * [Front panel](./hardware/testReports/TR_front-panel_1.0.0.md)
  * [Power entry module](./hardware/testReports/TR_power-entry_1.0.0.md)

# Hardware version 1.1
The hardware version 1.0 is working fine after patching. Ordering new hardware (i.e. this version 1.1) is expensive, wasteful, and time-consuming.

* Release binaries : will not be created
* Online Altium viewer (schematic, PCB, 3D view, Draftsman drawing, BoM)
  * [Logic board](https://365.altium.com/files/9CB82595-BE36-474F-A76E-B6EA8003FF0C)
  * Front panel : will not be created, changes from previous version are minor
  * Power entry module : will not be created, changes from previous version are minor

# Issues
* Power button needs to be pushed for more than 3 s to turn the unit on.  A power latch would be helpful here.
* When no wifi network is found, the screen remains black leaving the user without a clue.  The screen could show a helpful message.
* The unit goes into a temporary reboot loop during some songs until the start of the next song.  It might have something to do with illegal characters being shown on the display or simply a song text that is too long and causes buffer overruns.  To be investigated.
* The original rotary encoder library worked better.  The current one sometimes misses steps.

# Improvements
## Advert blocking
* To mute the adverts at power on, the radio should be muted up until 10 s after the song title has been received.  The radio should also be muted upon receiving "adbreak" as song title.

# Why web radio instead of DAB+?
* DAB+ is limited to local radio stations. Web radio gives access to radio stations from all over the world.
* DAB+ reception quality is not great indoors. The radio must be located near a window and the antenna must be fully extended.
* Sound quality won't probably be worse than DAB+. I'm using a cheap speaker anyway.
* DAB+ is free, but in most places, a Wi-Fi connection is available anyway. The data consumption is low (about 30 MB per hour for a low-quality 64kbps).
* DAB+ receiver modules are not widely available. The probably aren't cheap either.

I think DAB+ has its niche in car radios, but not in home radios.

----
The original repository can be found [here](https://github.com/LieBtrau/esp32-web-radio).
