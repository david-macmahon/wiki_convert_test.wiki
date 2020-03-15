__FORCETOC__

# Deprecation Warning

    The 2017 CASPER workshop was the last time these tutorial instructions will be updated here.
    Tutorials and their documentation are now stored in the CASPER tutorials repository, with
    instructions hosted on readthedocs.

**See <http://casper.berkeley.edu/index.php/getting-started/> for more
information and up to date links**

## Introduction

Welcome to the CASPER tutorials wiki page. Here you will find all the
tutorials for the four hardware platforms supported through the CASPER
Community:

1.  ROACH
2.  ROACH2
3.  SNAP
4.  SKARAB

Code for the tutorials can be found at [Casper Caltech Workshop 2017
Tutorials Help
Page](Casper_Caltech_Workshop_2017_Tutorials_Help_Page "wikilink")

It is recommended to start with the introduction tutorial for the
platform of your liking, then do that platform's GbE tutorial and
finally move onto the spectrometer or correlator tutorial.

SKARAB tutorials, which are somewhat different from their ROACH/SNAP
counterparts, can be found at the bottom of this page.

## Set up Guide and Help Page

[Casper Caltech Workshop 2017 Tutorials Help
Page](Casper_Caltech_Workshop_2017_Tutorials_Help_Page "wikilink")

We try to maintain working versions of the following tutorials:

#### Introduction to Simulink (ROACH)

If you are new to astronomy signal processing, here is [Tutorial 0: some
basic introduction in astronomy signal
processing](https://github.com/SparkePei/tut0). If you already have a
lot of experience on it, you can go directly to
[tutorial 1](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_ROACH2)
for CASPER FPGA design and implementation.

Introduction to Simulink, communication with FPGAs. Build a simple
program that flashes LEDs, counts and adds numbers on demand.

  - Communicate with an FPGA board using the CasperFpga python library
  - Includes step-by-step walkthrough for building your design,
    compiling it, loading onto ROACH and communicating with it.

Prerequisites:

  - Your enthusiastic self
  - A machine configured with MATLAB/ISE (for ROACH1/ROACH2) or
    MATLAB/Vivado (for SNAP/SKARAB)

[Tutorial 1 Instructions (ROACH2 &
SNAP)](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_ROACH2)

#### 10GbE Interface

Construct a design that transmits a counter over 10GbE to another ROACH
port. During this tutorial, you will learn more about the CASPER
hardware interfaces, communicating with ROACH remotely using KATCP and
the supplied Python libraries.

Prerequisites: Introduction tutorial (we expect conceptual understanding
of software registers and memory regions along with some basic Simulink
experience). Also useful, but not required, is some experience in
programming in Python, since the sample script for configuring and
controlling the system is provided in Python. You will need a
ROACH/ROACH2/or SNAP board and a 10GbE cable.

[Tutorial 2 Instructions
(ROACH2)](https://casper.berkeley.edu/wiki/Tutorial_10GbE_ROACH2)

#### Wideband Spectrometer

Build a 512MHz "wideband" spectrometer with 2048 FFT channels on ROACH.

This will introduce the ADC boards, the CASPER DSP libraries including
the wideband PFB and FFT blocks as well as demonstrate the use of vector
accumulators, shared BRAMs and readout through the PPC's 1GbE port. We
will make use of KATCP for remote control of the ROACHes using Python
libraries to plot the output.

Prerequisites: tutorials 1 and 2. This design is complete and tested
working. You'll need a ROACH board and either a katADC or an iADC board,
as well as a synthesiser / clock source.

[Tutorial 3
Instructions](https://casper.berkeley.edu/wiki/Wideband_Spectrometer)

#### Wideband Pocket Correlator

Build a wideband 2 antenna x 2 polarization correlator, for use on
ROACH. This is a good starting point for your field-deployable
correlator and demonstrates the use of requantisation after the FFT.

[Tutorial 4
Instructions](https://casper.berkeley.edu/wiki/Tutorial_Wideband_Pocket_Correlator)

#### Heterogeneous Instrumentation

*This Tutorial has **not** been updated for the 2017 Workshop*' ''

In this tutorial, you will learn how to use a combination of FPGA and
Graphics Processing Unit (GPU) technologies to build an astronomical
signal-processing instrument. The aim of the tutorial is to use a ROACH
board, along with a PC with an NVIDIA Fermi-class GPU to build a PFB
spectrometer. This tutorial consists of three parts - an FPGA design
that digitizes and transmits time-domain data from a ROACH board to a PC
over a 10GbE link, a data acquisition program in Python that records
this data to disk, and a CUDA/C GPU program that performs online
spectrometry.

[Tutorial 5
Instructions](https://casper.berkeley.edu/wiki/Tutorial_5:_Heterogeneous_Instrumentation)

[Tutorial 5 on
GIT](https://github.com/casper-astro/tutorials_devel/tree/master/tut5)

#### Introduction to embedding Verilog within a Simulink design

*This Tutorial has **not** been updated for the 2017 Workshop*' ''

This tutorial gives a brief introduction to embedding Verilog (or VHDL)
code in your Simulink models using the Xilinx "Black Box" block.

[Tutorial 6
Instructions](https://casper.berkeley.edu/wiki/Tutorial_HDL_Black_Box)

[Tutorial 6 on
GIT](https://github.com/casper-astro/tutorials_devel/tree/master/tut6)

#### Creating a Yellow Block

*This Tutorial has **not** been updated for the 2017 Workshop*' ''

This tutorial will guide you through the creation of a new yellow block
interface. Starting with a compile of a skeleton ROACH model, you will
learn how the various components of the CASPER toolflow work together to
automatically instantiate custom IP in a simulink compile.

[Tutorial 7
Instructions](https://casper.berkeley.edu/wiki/Tutorial_Yellow_Block)

[Tutorial 7 on
GIT](https://github.com/casper-astro/tutorials_devel/tree/master/tut7)

#### Using PlanAhead to close timing (easy introduction)

[Tutorial 8
Instructions](https://casper.berkeley.edu/wiki/Tutorial_PlanAhead)

#### HASHPIPE (High Availibility Shared Pipeline Engine)

This tutorial will guide you how to receive the packets through NICs and
move them to shared memory buffers for CPUs/GPUs processing based on
HASHPIPE.

[Tutorial 9 Instructions](https://casper.berkeley.edu/wiki/HASHPIPE)

## SKARAB

These tutorials were constructed using Xilinx Vivado 2016.2 and MATLAB
2016b. Other mutually compatible versions of Xilinx and MATLAB tools may
work correctly, but have not been tested.

<strong>PLEASE NOTE: As the control and monitoring of the SKARAB is done
through the Ethernet interface any SKARAB design requires a 40GbE yellow
block.</strong>

These tutorials use the tutorials_devel repo in the casper-astro
organisation, specifically the [workshop2017
branch](https://github.com/casper-astro/tutorials_devel/tree/workshop2017)

If you plan to use these tutorials on your own system, you are most
likely to have success if you use these libraries. [You can obtain them
from
github](https://casper.berkeley.edu/wiki/Casper_Caltech_Workshop_2017_Tutorials_Help_Page#Preparing_to_run_the_tutorials):

<code>git clone <https://github.com/casper-astro/tutorials_devel.git>

cd tutorials_devel

git checkout origin/workshop2017 -b workshop2017</code>

We try to maintain working versions of the following tutorials:

#### Introduction to Simulink (SKARAB)

Introduction to Simulink, communication with FPGAs. Build a simple
program that flashes LEDs, counts and adds numbers on demand.

  - Communicate with SKARAB's FPGA using the `casperfpga` python
    library.
  - Includes step-by-step walkthrough for building your design,
    compiling it, loading onto SKARAB and communicating with it.

Prerequisites:

  - Your enthusiastic self
  - Your computer with Vivado 2016.2, MATLAB R2016b, some form of
    connection to a SKARAB board, and Ubuntu 14.04 LTS.

[Tutorial Instructions
(SKARAB)](https://casper.berkeley.edu/wiki/Introduction_to_Simulink_SKARAB)

[Tutorial on
GIT](https://github.com/casper-astro/tutorials_devel/tree/workshop2017/vivado/skarab/tut_intro)

[Tutorial Model
Template](https://github.com/casper-astro/tutorials_devel/blob/workshop2017/vivado/skarab/tut_intro/skarab_tut_intro_template.slx)

[Tutorial Model
Solution](https://github.com/casper-astro/tutorials_devel/blob/workshop2017/vivado/skarab/tut_intro/skarab_tut_intro.slx)

#### 40GbE Interface

Construct a design that transmits a counter over 40GbE to another CH
port. During this tutorial, you will learn more about the CASPER
hardware interfaces, communicating with SKARAB remotely using
`casperfpga`.

Prerequisites: Introduction tutorial (we expect conceptual understanding
of software registers and PPC/FPGA mapped memory regions along with some
basic Simulink experience). Also useful, but not required, is some
experience in programming in Python, since the sample script for
configuring and controlling the system is provided in Python. You will
need a SKARAB board and a 40GbE cable.

[Tutorial 2 Instructions
(SKARAB)](https://casper.berkeley.edu/wiki/Tutorial_40GBE_SKARAB)

[Tutorial 2 on
GIT](https://github.com/casper-astro/tutorials_devel/tree/master/tut2)

[Tutorial 2 Model
File](https://raw.github.com/casper-astro/tutorials_devel/master/tut2/tut2.mdl.gz)

[Tutorial 2 Python control
script](https://raw.github.com/casper-astro/tutorials_devel/master/tut2/tut2.py)

#### HMC Interface

This tutorial will demonstrate to the user how to interface to the HMC
yellow block. Build a Simulink design that writes and reads test data
to/from the HMC memory at different data rates to demonstrate the type
of throughput the HMC can handle. During this tutorial, you will learn
about HMC memory addressing, HMC read data reordering and HMC memory
status monitoring. You will communicate with SKARAB remotely using
`casperfpga`.

Prerequisites: Introduction tutorial (we expect conceptual understanding
of software registers and uBlaze/FPGA mapped memory regions along with
some basic Simulink experience). Also useful, but not required, is some
experience in programming in Python, since the sample script for
configuring and controlling the system is provided in Python. You will
need a SKARAB board, a 40GbE cable or a 1GbE cable.

[Tutorial Instructions
(SKARAB)](https://casper.berkeley.edu/wiki/Tutorial_HMC)

[Tutorial on GIT
(SKARAB)](https://github.com/casper-astro/tutorials_devel/tree/workshop2017/vivado/skarab/tut_hmc)

#### Clocking Options

[Clocking Options](Clocking_Options "wikilink") - Notes on how to choose
a User IP Clock Source.

## Simulink

  - [Simulink
    Tutorial](http://casper.berkeley.edu/presentations/simulink_mask_scripting/SimulinkMaskScripting.html)
    - Simulink Mask Scripting (embedded video)

## Other Resources

  - [Xilinx Teaching
    Materials](http://www.xilinx.com/univ/teaching_material.htm)

## Deprecated Tutorials

[Old Tutorials](Old_Tutorials "wikilink")

__NOTOC__