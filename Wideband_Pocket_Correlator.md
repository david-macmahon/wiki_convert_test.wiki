<div style="color:#B22222;font-size:115%">

![SAlbcgt9_casper_logo-1.png](SAlbcgt9_casper_logo-1.png
"SAlbcgt9_casper_logo-1.png")

<b> Tutorial 4: Wideband Pocket Correlator </b>

Author: [W.New](W.New "wikilink") (Version 1). [Irappa M.
Halagali](user:Irappa "wikilink") , [Sandeep C.
Chaudhari](user:Sandeep "wikilink") , [Mekhala V.
Muley](user:Mekhala "wikilink") , [Shelton Gnanaraj
J.](user:Shelton "wikilink") (Version 2)

Expected completion time: 2 hours

</div>

-----



<div style="background:#FFFFFF;font-size:115%">

# Introduction

In this tutorial, you will create a simple Simulink design which uses
the iADC board on ROACH and the CASPER DSP blockset to process a
wideband signal, channelize it and output the visibilities through
ROACH's PowerPC.

By this stage, it is expected that you are familiar with the tutorials
[Introduction to Simulink](Introduction_to_Simulink "wikilink"),
[Implementation of a Green
Block](Coarse_Delay_Block_-_A_Green_Block "wikilink"), [10GbE
Interface](Tutorial_10GbE "wikilink") and are reasonably comfortable
with Simulink and basic Python. We will focus here on higher-level
design concepts, and will provide you with low-level detail
pre-implemented.

# Background

Some of this design is similar to that of
[Wideband_Spectrometer](Wideband_Spectrometer "wikilink") tutorial, so
completion of it is recommended.

## Antennae and Baselines

When doing correlation on a set of antennae we introduce the term
baseline. A baseline is the product of the signal from two antennas. We
calculate all baselines. For example, if we have 3 antennae, A, B and C,
we need to perform correlation across each baseline, AB, AC and BC. We
also need to do auto-correlations, which will give us the power in each
signal. ie AA, BB, CC. We will see this implemented later.

## Polarization

Dish type receivers are typically dual polarized (horizontal and
vertical feeds). Each polarization is fed into separate ADC inputs. When
correlating these antennae, we differentiate between full Stokes
correlation or a half Stokes method. A full Stokes correlator does cross
correlation between the different polarizations (i.e. for a given two
antennas, A and B, it multiplies the horizontal feed from A with the
vertical feed from B and vice-versa). A half stokes correlator only
correlates like polarizations with each other, thereby halving the
compute
requirements.

`   Our correlator here is a half Stokes correlator. We will be feeding the similar polarizations of two antennae to the two inputs of the single ADC.`

## The Correlator

The correlator we will be designing is a 2 antenna single channel
correlator i.e it takes the similar polarization from two antenna and
correlates the signal, hence we will be populating only one adc board on
the ROACH.

# Setup

Click here for [Complete information of Turorial Lab &
Setup](LOCATIONSandFILES "wikilink") at Casper Workshop 2011, Pune,
India. The lab at the workshop is pre-configured with the CASPER
libraries, Matlab and Xilinx tools. If you want to try this tutorial in
your lab, please refer the topics : H/W & S/W requirements and SET-UP of
Tutorials at WORKSHOP 2011 ,Compiling the Design & Programming on ROACH
FPGA and Locations & Files information for the WORKSHOP 2011 wherever
applicable in the link [Complete information of Turorial Lab &
Setup](LOCATIONSandFILES "wikilink").

# Creating Your Design

Start Matlab and open Simulink (either by typing simulink on the Matlab
command line, or by clicking the Simulink icon in the taskbar). Create a
new model and add the Xilinx System Generator and XSG core config blocks
as before in Introduction to simulink.

## System Generator and XSG Blocks

![Wb_poco_5.1.1.png‎](Wb_poco_5.1.1.png‎ "Wb_poco_5.1.1.png‎") By now
you should have used these blocks a number of times. Pull the System
Generator block into your design from the Xilinx Blockset menu under
Basic Elements. The settings can be left on default.

The XSG block can be found under the BEE_XPS System Blockset. Set the
Hardware platform to ROACH:sx95t, the Clock Source to adc0_clk and the
rest of the configuration as the default.

Make sure you have an ADC plugged into ZDOK0 to supply the FPGA's
clock\!

Set the XSG core config block as shown below

![Wb_poco_5.1.1.1.png‎](Wb_poco_5.1.1.1.png‎ "Wb_poco_5.1.1.1.png‎")

## Sync Generator

![Wb_poco_5.1.2.png](Wb_poco_5.1.2.png "Wb_poco_5.1.2.png")

The Sync Generator puts out a sync pulse which is used to synchronize
the blocks in the design. See the CASPER memo on sync pulse generation
for a detailed explanation and the iBOB iADC tutorial for an example on
its basic use.

Whenever a sys_rst is given through the software register a mrst signal
is generated which resets the entire MAC block. Sync pulse is generated
with a period of 2^27 clock cycles and resets all the blocks.

## ADC

![Wb_poco_5.1.3.png](Wb_poco_5.1.3.png "Wb_poco_5.1.3.png")

Connection of the ADC is as in Wideband Spectrometer tutorial except for
the sync outputs.

Set up the ADC as shown below

![Wb_poco_5.1.3.1.png](Wb_poco_5.1.3.1.png "Wb_poco_5.1.3.1.png")

For the purposes of simulation (and to satisfy Simulink's requirements
that all inputs be connected), we need to put input signals into the
ADCs. These blocks are pulse generators in the case of sync inputs and
any analogue source for the RF inputs (noise, CW tones etc).

The set up for these blocks is as shown below

![Wb_poco_5.1.3.2.png](Wb_poco_5.1.3.2.png "Wb_poco_5.1.3.2.png")
![Wb_poco_5.1.3.3.png](Wb_poco_5.1.3.3.png "Wb_poco_5.1.3.3.png")

## Software Registers

![Wb_poco_5.1.4.png](Wb_poco_5.1.4.png "Wb_poco_5.1.4.png")

This part of the Simulink design sets up a software register which can
be configured through the controlling software from the PC to control
the correlator. Set the yellow software register's IO direction as from
processor. You can find it in the BEE_XPS System blockset. The constant
block input to this register is used only for simulation.

There are several such software registers in the design, a couple of
those are shown in the above figure.

## Coarse Delay Block

![Wb_poco_5.1.5.png](Wb_poco_5.1.5.png "Wb_poco_5.1.5.png")

The coarse delay block can be found under Casper DSP Blockset → Delays.
The delay block is used to delay the simultaneous data stream by
specified number of clock cycles.

Configure the delay blocks as shown below

![Wb_poco_5.1.5.1.png‎](Wb_poco_5.1.5.1.png‎ "Wb_poco_5.1.5.1.png‎")

## PFB and FFTs

The PFB FIR and FFT are the heart of this design. The PFB and the FFT
are connected as shown below

![Wb_poco_5.1.6.png‎](Wb_poco_5.1.6.png‎ "Wb_poco_5.1.6.png‎")

Configure the PFB_FIR_real blocks as shown below

![Wb_poco_5.1.6.1.png‎](Wb_poco_5.1.6.1.png‎ "Wb_poco_5.1.6.1.png‎")

Downshifting
block

`   There is potential to overflow the first FFT stage if the input is periodic or signal levels are high as shifting inside the FFT is only performed after each butterfly stage calculation. For this reason, we  recommend casting any inputs up to 18 bits with the binary point at position 17 (thus keeping the range of values -1 to 1), and then downshifting by 1 bit to place the signal in one less than the most significant bits.`

![Wb_poco_5.1.6.2.png‎](Wb_poco_5.1.6.2.png‎ "Wb_poco_5.1.6.2.png‎")

The downshifing block is a static block and hence is not present in the
casper library. The block has to be copied from the
“\[TUT4_MDL_DOWNSHIFT_FILE\]” mdl file present in the location
“\[STD_MDL_DIR\]”.

The fft_wide_band_real block should be configured as follows

![Wb_poco_5.1.6.3.png‎](Wb_poco_5.1.6.3.png‎ "Wb_poco_5.1.6.3.png‎")

## Fine Delay Block

![Screenshot.png‎‎](Screenshot.png‎‎ "Screenshot.png‎‎")

The fine delay block is parameterised as shown below

![Screenshot-1.png‎](Screenshot-1.png‎ "Screenshot-1.png‎")

## Equiliser

The equaliser block is set to 512 FFT channels and the Subsystem is
designed as seen below. The equiliser reduces the bit growth that was
introduced in the PFB and FFT. We can do this because we do not need the
full dynamic range.

![Wb_poco_5.1.8.png‎](Wb_poco_5.1.8.png‎ "Wb_poco_5.1.8.png‎")

The block is a static block and hence is not present in the casper
library. The block has to be copied from the “\[TUT4_MDL_EQ_FILE\]”
mdl file present in the location “\[STD_MDL_DIR\]”.

## LEDs

The following sections are more periphery to the design and will only be
touched on. By now you should be comfortable putting the blocks together
and be able to figure out many of the values and parameters.

As a kind of debug output we can wire up the LEDs to certain signals. We
light an LED with every sync pulse. This is a sort of heartbeat showing
that the design is clocking and the FPGA is running.

The led “led_new_acc” gives a visual indication of when an
accumulation is complete while the “led_overflow” led indicates any
clipping encountered in ADC, FFT or Qunatiser stages.

Since the signals might be too short to light up an LED and for us to
actually see it (consider the case where a single ADC sample overflows;
1/800MHz is 1.25nS – much too short for the human eye to see) we add a
negedge delay block which delays the negative edge of a block, thereby
extending the positive pulse. A length of 2^23 gives about a 10ms pulse.

![Wb_poco_5.1.9.png‎](Wb_poco_5.1.9.png‎ "Wb_poco_5.1.9.png‎")

## The MAC operation

The multiply and accumulate is performed in the dir_x (direct-x)
blocks, so named because baselines are calculated directly, in parallel
(as opposed to the packetised correlators' X engines which process
serially).

Accumulation for each baseline takes place in BRAM using the same simple
vector accumulator used in the Wideband spectrometer tutorial.

![Wb_poco_5.1.10.png‎](Wb_poco_5.1.10.png‎ "Wb_poco_5.1.10.png‎")

The MAC block is a static block and hence is not present in the casper
library. The block has to be copied from the “\[TUT4_MDL_MAC_FILE\]”
mdl file present in the location “\[STD_MDL_DIR\]”.

CONTROL:

Sys_rst software register is for resetting the complete design. Sync
LED provides a “heartbeat” signal to instantly see if your design is
clocked sensibly. Similarly the coarse delay, fractional delay and
fringe stop values can be provided runtime via script. New accumulation
LED gives a visual indication of data rates and dump times. Also the
Overflow LED is the indication of data overflow at any stage in the
design flow.

# Compilation

By giving bee_xps command in the matlab window we will get a pop-up.
Make sure the file displayed in the pop-up is correct and then press RUN
to start the compilation. After compilation, it creates a directory
named after the model file name without the .mdl extension. There is a
sub directory named bit_files. In this bit_files directory there are
.bit and .bof file. We need the .bof file to program the FPGA.

You need to copy this .bof file at location \[FPGA_PROG_BOF_DIR\]
after changing the permissions of the file.

eg. for the bof file \[TUT4_BOF_FILE\] in the area \[STD_BOF_DIR\]

$ chmod a+x \[STD_BOF_DIR\]/\[TUT4_BOF_FILE\]

$ cp \[STD_BOF_DIR\]/\[TUT4_BOF_FILE\] \[FPGA_PROG_BOF_DIR\]

# Software

The python scripts are located in the “\[STD_PYSCRIPT_DIR\]”
directory. We first need to run “\[TUT4_CONFIG_PYSCRIPT_FILE\]” to
program the FPGA and configure the design. Then we can run the script
“\[TUT4_PLOT_PYSCRIPT_FILE\]” to plot the self, cross and the
phase.

Usage:\[STD_PYSCRIPT_DIR\]/\[TUT4_CONFIG_PYSCRIPT_FILE\]
<ROACH name/IP> -b <bof file>

eg. $\[STD_PYSCRIPT_DIR\]/\[TUT4_CONFIG_PYSCRIPT_FILE\] roach030172
-b
\[TUT4_BOF_FILE\]

`            Enter the corresponding Location/File names and roach name/IP.`
`   `

Note : Enter your roach number\! You will see on display.

$\[STD_PYSCRIPT_DIR\]/\[TUT4_PLOT_PYSCRIPT_FILE\] <ROACH name/IP>
-l

`            Enter the corresponding Location/File names and roach name/IP.`

This script grabs auto-correlations, cross-correlation and the phase
from the brams and plots them. The following plot gives the self
spectrum, cross correlation and the phase between the two input signals.

![Wb_poco_5.1.11.png‎](Wb_poco_5.1.11.png‎ "Wb_poco_5.1.11.png‎")

# Conclusion

Pocket correlator tutorial completed. We have observed the
auto-correlations AA & BB for the two inputs we have fed to iADC and we
have also observed the cross power and phase spectrum.