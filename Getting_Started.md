This page seeks to provide the most pertinent information for getting
started with the CASPER design methodology.

## Overview

If you are new to the CASPER collaboration, the following videos and
paper provide a good overview of the CASPER design philosophy, hardware
capability, and projects within the collaboration:

  - [CASPER Workshop 2007 - Intro and Overview by Dan
    Werthimer](http://casper.berkeley.edu/presentations/workshop_july07/1_01_dan_werthimer-introduction_and_overview.avi_XVID.avi)
  - [CASPER Workshop 2008 - Intro and Overview by Dan
    Werthimer](http://casper.berkeley.edu/presentations/workshop_august08/xvid/01-danwert.xvid.avi)

<!-- end list -->

  - ["A New Approach to Radio Astronomy Signal
    Processing,"](http://casper.berkeley.edu/papers/200509URSI.pdf)

## Using Simulink/SysGen and the CASPER design environment

The CASPER toolflow uses Simulink-based design environment. For an
introduction to working in Simulink and using the **casper_library**
DSP blocks, please watch:

  - [CASPER Workshop 2007 - Simulink Overview by Aaron
    Parsons](http://casper.berkeley.edu/presentations/workshop_july07/1_02-aaron_parsons-simulink.avi_XVID.avi)

For an overview of how to use the **bee_xps** interface system
libraries and an introduction to how the toolflow works, see:

  - [CASPER Workshop 2007 - Infrastructure Libraries by Henry
    Chen](http://casper.berkeley.edu/presentations/workshop_july07/1_04-henry_chen-infrastructure_library.avi_XVID.avi)

## Setting Up Your ROACH/ROACH2 Boards

  - [Getting Started with ROACH](Getting_Started_with_ROACH "wikilink")
  - [Getting Started with
    ROACH2](Getting_Started_with_ROACH2 "wikilink")

## Getting Started

To get set up and running with the CASPER toolflow, you'll need to
install all the various tools and acquire the CASPER-developed
libraries. Details of that can be found at:

  - [Getting and setting up tools and
    libraries](MSSGE_Toolflow_Setup "wikilink")

Once you have all the tools and libraries installed, there is an
introductory tutorial that walks you through compiling your first
design:

  - [Design tutorial](http://casper.berkeley.edu/doc/ibob_tutorial.pdf)

After completing the Design tutorial you can go through this tutorial on
using some of the CASPER blocks to capture ADC data and compute the
summed power:

  - [ADC/iBOB
    tutorial](http://casper.berkeley.edu/doc/ibob_adc_tutorial.pdf)

<!-- end list -->

  - [ADC/iBOB tutorial example model
    file](http://casper.berkeley.edu/doc/adc_tutorial.mdl)

## Using the Libraries and Toolflow

  - [Advanced tutorial (Spectrometer
    design)](http://casper.berkeley.edu/presentations/workshop_august08/xvid/02-andrew_and_mark.xvid.avi)
  - [Sync pulse usage
    memo](http://casper.berkeley.edu/memos/sync_memo_v1.pdf)
  - [Common design
    gotchas](http://casper.berkeley.edu/presentations/workshop_august08/xvid/06-henry-faq.xvid.avi)

## Additional Information

The referenced videos provide a good start to using the tools, but more
information is available from the other workshop lectures:

  - [Video lectures from the Summer 2007 CASPER
    workshop](http://casper.berkeley.edu/video_lectures.php#Workshop2007).
  - [Video lectures from the Summer 2008 CASPER
    workshop](http://casper.berkeley.edu/video_lectures.php#Workshop2008).

For more detailed information about using the library blocks, refer to
the [Library Block Documentation](Block_Documentation "wikilink") page.

While CASPER contributors strive to keep toolflow and libraries in a
usable state, please remember that much of it are works in progress,
especially as we continue to develop and update. As such, there are
sometimes glitches, gotchas, idiosyncrasies, and outright errors that
may crop up as you use the design tools.

After going through all of the prescribed materials, please subscribe to
the CASPER mailing list by going to <http://lists.berkeley.edu> and
joining **casper (at) lists (dot) berkeley (dot) edu**. On the list,
many experienced users of the tools can help you with any issues that
aren't yet covered by the documentation and references.