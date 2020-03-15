The ROACH Motel is a 1.3U enclosure, with mounting holes for an ATX size
PCB, the Sunpower PSU, dual ADCs and cutouts for the ROACH rear panel.
Provision is made for custom front faces, including holes for LEDs and
ADCs. The Enclosure is designed to be compatible with a 19" computer
rack when fitted with Intel's AXXBASICRAIL kit.

The box is "RFI aware" (meaning that it was designed with RFI
considerations), but it is not RFI tight. It offers ~60dB of shielding?
(requires verification), with most of the leakage coming from the power
cable and peripheral leads (eg. ethernet jack). Seams are welded shut
and removable panels have overlapping edges.

Provision is made for a Mini-Circuits type two-way splitter to be
mounted internally (for feeding clocks to the ADCs) and there is
sufficient space for additional RF components, should these be necessary
in your application (see pictures below).

You might want to consider adding a heatsink to your PPC to aid cooling.

## Design Philosophy

DESIGN: The ROACH enclosure was designed to be manufactured using a
single sheet of aluminium to achieve a high level of RFI shielding. The
design allows for all seams to be welded with no riveting required for
separate panels. Each wall of the box has a double fold, that is an
L-bend off the base and an L-bend into the top surface for the LID. A
further step on the top surface creates a recess for the LID. A gasket
can be fitted to this recess to improve the overall shielding of the
enclosure. The rear edge of the LID is formed into a L-bend which again
provides improved shielding. All VENT holes have been carefully designed
to keep the Shielding Effectiveness as high as possible.

MATERIAL: Aluminium was chosen for two reasons, firstly due to it's
light weight and secondly with corrosion in mind. The enclosure should
not be susceptible to corrosion while retaining it's conductive
properties. Aluminium can be coated to prevent corrosion and still
retain it's electrical conductivity through a chemical Kenverting
process. Basically, the lighter the colour the better the conductivity.

## Thermal Simulations

The cooling solution for ROACH 1 hardware was designed using *CFdesign*
by Blue Ridge Numerics.

## Production Prototype Manufacturing Files

[Media:K8000_0030V3.zip‎‎](Media:K8000_0030V3.zip‎‎ "wikilink"),
Version 3 is the first release of the manufacturing files.

[Media:K8000-0030v4.zip‎](Media:K8000-0030v4.zip‎ "wikilink"), Version 4
includes the following changes:

Serial port mounting hole diameter increased, Exhaust Vent holes
shifted, FAN securing hardware modified, Extra RAIL mounting holes
added, EARTHing screw hole added to rear panel.

[Media:K8000_0030V5.zip‎](Media:K8000_0030V5.zip‎ "wikilink"), Current
Release (11 March 2011)

**Labeling and Manufacture Drawings**

[Media:K8000_0030V5.pdf](Media:K8000_0030V5.pdf "wikilink") Insert and
Standoff
locations

[Media:K8000_0030V4_backpanel.pdf](Media:K8000_0030V4_backpanel.pdf "wikilink")
Backpanel
Engraving/Labeling

[Media:ska_1-3u_frontface.pdf](Media:ska_1-3u_frontface.pdf "wikilink")
Custom Front Face,

The manufacturing file for this front face is found in the above ZIP
file "K8000_0030V5.zip". Specify to the manufacturer which of the RF
input holes are to be used or omitted. See the Frontface_F.pdf and
Frontface_X.pdf below.

[Media:Frontface_F.pdf](Media:Frontface_F.pdf "wikilink") SKA's Custom
F-Engine Front Face

[Media:Frontface_X.pdf](Media:Frontface_X.pdf "wikilink") SKA's Custom
X-Engine Front Face

[Media: front face pics](Media:_front_face_pics "wikilink")

[Media:Lid securing
extrusion.jpg](Media:Lid_securing_extrusion.jpg "wikilink") Closeup
detail of the Lid Securing Extrusion

[Media:Backpanel
engraving.jpg](Media:Backpanel_engraving.jpg "wikilink") Closeup detail
of SKA's Backpanel Engraving

## Roach Enclosure Hardware List (BOM)

[Media:Roach_LRU_BOM.xls](Media:Roach_LRU_BOM.xls "wikilink")

The BOM file lists all the designed in parts and extras used in the
Roach Motel by the South African team.

## LED Status PCB

The LED status PCB interfaces to the front panel of the Roach Motel and
displays ROACH status, driven by GPIO.

**HINT:** An assembly JIG will have to be constructed to ensure the
correct height of the 3mm LED's when soldering. The LED board and ROACH
enclosure are designed in such a way that the LED's just slightly
protrude through the enclosure front panel.

**Circuit and GERBER files**

[Media:K3000-0176_B.pdf](Media:K3000-0176_B.pdf "wikilink") PDF of
Schematics

[Media:K3000-0176.zip](Media:K3000-0176.zip "wikilink") Gerber files

[Media:Assembly
Drawings_Designator.pdf](Media:Assembly_Drawings_Designator.pdf "wikilink"),
[Media:Assembly
Drawings_Comment.pdf](Media:Assembly_Drawings_Comment.pdf "wikilink")
Assembly Drawings

[Media:K3000-0176_top.JPG](Media:K3000-0176_top.JPG "wikilink"),
[Media:K3000-0176_bottom.JPG](Media:K3000-0176_bottom.JPG "wikilink")
Altium 3D Images

[Media:Status LED pcb.jpg](Media:Status_LED_pcb.jpg "wikilink") Photo of
PCB.

## Production Prototype

![Image:1.3U_Enclosure_Front.JPG](1.3U_Enclosure_Front.JPG
"Image:1.3U_Enclosure_Front.JPG")

![Image:1.3U_Enclosure_Rear.JPG](1.3U_Enclosure_Rear.JPG
"Image:1.3U_Enclosure_Rear.JPG")

![Image:1.3U_Enclosure_Top.JPG](1.3U_Enclosure_Top.JPG
"Image:1.3U_Enclosure_Top.JPG")

## 3D model CAD Drawings

CAD Model of the 1.3U_Enclosure_Front view

![`1.3U_Enclosure_F_112009.jpg`](1.3U_Enclosure_F_112009.jpg
"1.3U_Enclosure_F_112009.jpg")

CAD Model of the 1.3U_Enclosure_Rear view

![`1.3U_Enclosure_R_112009.jpg`](1.3U_Enclosure_R_112009.jpg
"1.3U_Enclosure_R_112009.jpg")

## First Prototype Photos

Some images of the first prototype...

![ROACH_Motel_27092009631.jpg](ROACH_Motel_27092009631.jpg
"ROACH_Motel_27092009631.jpg")
![ROACH_Motel_27092009632.jpg](ROACH_Motel_27092009632.jpg
"ROACH_Motel_27092009632.jpg")
![ROACH_Motel_27092009633.jpg](ROACH_Motel_27092009633.jpg
"ROACH_Motel_27092009633.jpg")
![ROACH_Motel_27092009634.jpg](ROACH_Motel_27092009634.jpg
"ROACH_Motel_27092009634.jpg")
![ROACH_Motel_27092009635.jpg](ROACH_Motel_27092009635.jpg
"ROACH_Motel_27092009635.jpg")
![ROACH_Motel_27092009636.jpg](ROACH_Motel_27092009636.jpg
"ROACH_Motel_27092009636.jpg")
![ROACH_Motel_27092009637.jpg](ROACH_Motel_27092009637.jpg
"ROACH_Motel_27092009637.jpg")