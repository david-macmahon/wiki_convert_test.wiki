<div align="center" style="font-size:200%">

<font color="SteelBlue">**SPEAD: Streaming Protocol for Exchanging
Astronomical Data**</font>

</div>

J. Manley, M. Welz, A. Parsons, S. Ratcliffe, R. van
Rooyen

-----

\*;http://casper.berkeley.edu/astrobaki/images/9/93/SPEADsignedRelease.pdf

  -
    The first official release of the SPEAD specification document
    describing a datastream format suitable for use by radio astronomy
    instruments.

<!-- end list -->

  - [SPEAD Recommended
    Practice](media:Spead_recommended_practice_revC.pdf "wikilink")

<!-- end list -->

  -
    A document describing the recommended use of the SPEAD
protocol.

\*;http://casper.berkeley.edu/wiki/images/1/11/NRF-KAT7-6.0-IFCE-002-Rev4.pdf

  -
    The "KATCP" control protocol as reference document.

\*;https://github.com/ska-sa/PySPEAD

  -
    A fast and light Python implementation of the Streaming Protocol for
    the Exchanged of Astronomical Data (SPEAD)

\*;https://github.com/ska-sa/spead2

  -
    A newer Python and C++ implementation of SPEAD, with better
    performance and correctness, and Python 3 support

-----

# Example Packet Exchange

High resolution images from appendix examples in SPEAD specification
document for display and reference.

Creating *ItemDescriptor*s to define 3 variables for transmission using
SPEAD-64-40.

![spead_itemdescriptor_transmit.png](spead_itemdescriptor_transmit.png
"spead_itemdescriptor_transmit.png")

Once an *Item* has been described, data packet transmission can begin.
In Step 3 of this example we use ridiculously small packets to
demonstrate fragmentation.
![spead_itemdescriptor_data.png](spead_itemdescriptor_data.png
"spead_itemdescriptor_data.png")