Many CASPER instruments use reconfigurable open-source hardware built
around Xilinx FPGAs.

A typical CASPER instrument will have a \[SNAP\] board, or one or two
ADC boards connected to a \[ROACH\] for signal acquisition and a small
amount of pre-processing and will send data over a network link to a
other FPGA boards or commodity CPUs and GPUs, which will perform the
bulk of the signal processing.

Currently available CASPER-supported FPGA boards are shown in the matrix
below. This support matrix is subject to change over time.
![hw-matrix.png](hw-matrix.png "hw-matrix.png")

For information about acquiring CASPER hardware, click
[here](How_to_acquire_CASPER_hardware "wikilink").

### Processing Boards

  - [IBOB](IBOB "wikilink") (2005 - present | Virtex-II Pro)
  - [BEE2](BEE2 "wikilink") (2005 - present | 5x Virtex-II Pro)
  - [ROACH](ROACH "wikilink") (2009 - present | Virtex 5
    SXT95/LXT110/LXT155)
  - [ROACH2](ROACH2 "wikilink") (2010 | Virtex 6)
  - [ROACH-2 Revision 2](ROACH-2_Revision_2 "wikilink") (2012 | Virtex
    6)
  - [Smart Network ADC Processor (SNAP - was
    DAB-HERALD)](SNAP "wikilink") (2014 | Kintex7, 12x250 Msps, 6x500
    Msps, 3x1 Gsps)

<!-- end list -->

  -
    3 x HMCAD1511 ADC's, Kintex7 FPGA, and SFP+ 10Gbe

<!-- end list -->

  - [SNAP2](SNAP2 "wikilink") (2017) | Kintex Ultrascale)
  - [SKARAB](SKARAB "wikilink") (2017) | Virtex 7)

### Mezzanine Boards

##### Data Transport

  - [CX4](CX4 "wikilink") (3 x CX4 Mezzanine board)
  - [SFP+](SFP+ "wikilink") (Quad SFP+ Mezzanine board)
  - [SKARAB
    QSFP+](https://casper.berkeley.edu/wiki/SKARAB#QSFP.2B_Mezzanine_Card)
    (QSFP+, 40GbE, 4 ports Mezzanine board)

##### Data Storage

  - [SKARAB
    HMC](https://casper.berkeley.edu/wiki/SKARAB#HMC_Mezzanine_Card)
    (Hybrid Memory Cube, 4GB, 32Gbps, 2 link, serialised Mezzanine
    board)

##### ADCs

  - [ADC2x1000-8](ADC2x1000-8 "wikilink") (2005 - present | dual
    1GSa/sec)

<!-- end list -->

  -
    Dual 8-bit, 1000Msps (or single 8-bit 2000Msps), Atmel/e2v
    AT84AD001B ADC

<!-- end list -->

  - [ADC1x3000-8](ADC1x3000-8 "wikilink") (2007 - present | 3GSa/sec)

<!-- end list -->

  -
    Single-8 bit, 3000Msps National ADC083000 ADC

<!-- end list -->

  - [64ADCx64-12](64ADCx64-12 "wikilink") (2008 - present | 64x
    50MSa/sec)

<!-- end list -->

  -
    64 inputs, 64 Msps, 12 bit, double wide board

<!-- end list -->

  - [ADC4x250-8](ADC4x250-8 "wikilink") (2008 - present | quad
    250MSa/sec)

<!-- end list -->

  -
    Quad 8-bit, 250 Msps, Analog Devices AD9480 ADC

<!-- end list -->

  - [ADC2x550-12](ADC2x550-12 "wikilink") (2009 - present | dual 550
    Msps)

<!-- end list -->

  -
    Dual 12-bit, 550 Msps, TI ADS54RF63I

<!-- end list -->

  - [ADC2x400-14](ADC2x400-14 "wikilink") (2009 - present | dual 400
    Msps)

<!-- end list -->

  -
    Dual 14-bit, 400 Msps, TI ADS5474

<!-- end list -->

  - [KatADC](KatADC "wikilink") (2010 - present | dual 1.5GSPS or single
    3.0GSPS)

<!-- end list -->

  -
    Dual 8-bit 1.5GSPS (or Single 8-bit 3.0GSPS), National Semiconductor
    *(now Texas Instruments)* ADC08D1520 ADC, RF Front-End

<!-- end list -->

  - [ADC1x5000-8](ADC1x5000-8 "wikilink") (2010-present | Single 5.0 or
    dual 2.5 GS/s, 4/8 bit versions)
  - [Next Generation Samplers](Next_Generation_Samplers "wikilink")
    (2011+ | \>3GSPS)
  - [ADC16x250-8](ADC16x250-8 "wikilink") (Q2 2012 - present)

<!-- end list -->

  -
    16,8,4 inputs 8 bits 250,500,1000 MSPS, Hittite HMCAD1511, various
    input formats

<!-- end list -->

  - [ADC1x10000-4](ADC1x10000-4 "wikilink") (2012-2016.9 | Single 10.0
    GS/s, 4 bit versions)

<!-- end list -->

  -
    We have couple of boards available, if interested, please
    email:homin@asiaa.sinica.edu.tw, all information is :
    [adc10G](http://stacks.iop.org/1538-3873/128/i=969/a=115002)

<!-- end list -->

  - [ADC1X2200-10](ADC1X2200-10 "wikilink") (2012 - 2014 | Single
    2.2GSPS, 10-bit) ***(Device obsolete/discontinued - will be
    unavailable for purchase from 11 November 2017. [See product
    bulletin.](https://casper.berkeley.edu/wiki/images/8/8b/Product_Bulletin_TE2V-PB170811-01.pdf))***

<!-- end list -->

  -
    Single 10-bit 2.2GSPS, e2v AT84AS008 ADC & AT84CS001 DMUX

<!-- end list -->

  - [Smart Network ADC Processor (SNAP - was
    DAB-HERALD)](DAB-HERALD "wikilink") (2014 - | Kintex7, 12x250 Msps,
    6x500 Msps, 3x1 Gsps)

<!-- end list -->

  -
    3 x HMCAD1511 ADC's, Kintex7 FPGA, and SFP+ 10Gbe

<!-- end list -->

  - [SKARAB
    ADC32RF45X2](https://casper.berkeley.edu/wiki/SKARAB#ADC_Mezzanine_Card)
    (2017 - | ADC, 4 channel, 3.0GSPS, 14 bit, RF input up to 4.0GHz,
    JESD204B)

<!-- end list -->

  -
    2 x Dual 14 bit TI ADC32RF45 ADC's

##### DAC Boards

  - [DAC2x1000-16](DAC2x1000-16 "wikilink")

<!-- end list -->

  -
    Dual 16-bit, 1000 Msps, TI DAC5681

### Suggested Supporting Equipment

  - [Cables](Equipment_Cables "wikilink")
  - Power Supplies
  - [ROACH Enclosures](Enclosures "wikilink")
  - [Recommended 10 GbE
    Hardware](Recommended_10_GbE_Hardware "wikilink")
  - [Inexpensive Synthesizer
    Boards](Inexpensive_Synthesizer_Boards "wikilink")
  - [Expensive Synthesizers](Expensive_Synthesizers "wikilink")
  - [CASPER Z-DOK Compatibility](CASPER_Z-DOK_Compatibility "wikilink")
  - [JTAG repeater](JTAG_repeater "wikilink")
  - [16 way 1PPS driver](16_way_1PPS_driver "wikilink")
  - [SMA to Vport adapter](SMA_to_Vport_adapter "wikilink")
  - [SMA to RJ45 adapter](SMA_to_RJ45_adapter "wikilink")
  - [noise sources](noise_sources "wikilink")
  - [32 Way Splitter Clock
    Distribution](https://casper.berkeley.edu/wiki/images/c/c8/Splitter_clock_distribution_32way_.pdf)
  - [Avalanche photo diode
    (APD)](Avalanche_photo_diode_\(APD\) "wikilink")

__NOTOC__