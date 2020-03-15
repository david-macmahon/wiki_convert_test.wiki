## People

[Griffin Foster](User:gfoster "wikilink")

[Peter McMahon](User:Pmcmahon "wikilink")

[Andrew Siemion](User:siemion "wikilink")

Joeri van Leeuwen

Geoff Bower

Dan Werthimer

## Experiment and Instrumentation

The ATA Fly's Eye experiment, aka FindPulse, uses the 42
currently-installed dishes at ATA to search for radio transients. The
experiment began December 20, 2007. In the nominal configuration, the
experiment points each of the 42 dishes in different directions to cover
a total of 150 square degrees on the sky (at L-band).

The instrumentation consists of 11 IBOBs, which each behave as 4
independent spectrometers, each of which individually processes a 209.5
MHz band over 128 spectral channels with a 0.6 ms integration time. The
experiment is currently operating in L-band, although this may change
via the ATA tunable IF. The design is similar to the [Pocket
Correlator](Pocket_Correlator "wikilink"); the most important difference
is that the calculation of cross-terms between the 4 inputs has been
removed.

Readout is done via the 100MbE port on each IBOB. The CAT cables are
connected to a 1GbE switch, which is connected to a data storage server.
Data is sent using UDP at a rate of approximately 7Mbit/sec per IBOB,
yielding an aggregate data rate of ~77Mbit/sec.

Data are then dedispersed and searched for pulses on a compute node.

## Deployment

The Fly's Eye hardware was deployed at Hat Creek/ATA over 19 and 20
December 2007. Basic data recording and control facilities are in place,
and the system has passed several sanity checks including detection of a
transmitted chirp pulse. Photos from the deployment are available
[here](http://casper.berkeley.edu/gallery_2007_12_ataflyseye.php), as
well as a [list of antenna-to-IBOB
connections](ATA_"Fly's_Eye"_antenna_connections "wikilink") and [notes
on the computer installs](FlyEye_Node "wikilink").

![ATA_Fly's_Eye.jpg](ATA_Fly's_Eye.jpg
"ATA_Fly's_Eye.jpg")

## Results

### [Internal Fly's Eye Results Page](Internal_Fly's_Eye_Results_Page "wikilink")

### [FE Satellite Detection](FE_Satellite_Detection "wikilink")

## Operation Instructions

A set of
[instructions](ATA_"Fly's_Eye"_Operation_Instructions "wikilink") for
operating the Fly's Eye experiment at ATA has been compiled.

## People

Fly's Eye Team:

Geoff Bower (UCB Astronomy), Griffin Foster (CASPER), [Peter
McMahon](User:Pmcmahon "wikilink") (CASPER, KAT), Andrew Siemion
(CASPER), [Joeri van Leeuwen](User:Joeri "wikilink") (UCB Astronomy,
CASPER), Mark Wagner, Dan Werthimer (UCB SSL, CASPER)

With Advice and Assistance From:

Don Backer (UCB Astronomy, RAL, CASPER), Colby Craybill (RAL), Matt
Dexter (RAL, CASPER), David McMahon (RAL, CASPER), Mel Wright (UCB
Astronomy, RAL, CASPER)

The idea for this experiment was suggested by Jim Cordes (Cornell)

## Documentation

Andrew Siemion. ["The Fly's Eye: Instrumentation for Detection of Radio
Ephemeron"](http://casper.berkeley.edu/papers/siemion_ug_thesis.pdf) AB
Undergraduate Honors Thesis, Department of Astronomy, University of
California, Berkeley. Jan 2008.

Peter McMahon. ["Adventures in Radio Astronomy Instrumentation and
Signal
Processing"](http://casper.berkeley.edu/papers/McMahon-Thesis.pdf) M.Sc.
Thesis, Department of Electrical Engineering, University of Cape Town.
July 2008. *Chapter 3 -- The Fly's Eye: Instrumentation for the
Detection of Millisecond Radio Pulses*

The Fly's Eye and SETI Teams. ["New SETI Sky Surveys for Radio
Pulses"](http://arxiv.org/abs/0811.3046) arXiv preprint. November 2008.

## Data

Some of the [Fly's Eye Data](FE_Data "wikilink") can be downloaded
[here](FE_Data "wikilink").

## Images

![KghqZqGi_flyeye.png](KghqZqGi_flyeye.png "KghqZqGi_flyeye.png")
![KghqZqGi_FlysEyeArchitecture-Control.png](KghqZqGi_FlysEyeArchitecture-Control.png
"KghqZqGi_FlysEyeArchitecture-Control.png")
![KghqZqGi_FlysEyeArchitecture-Instrument.png](KghqZqGi_FlysEyeArchitecture-Instrument.png
"KghqZqGi_FlysEyeArchitecture-Instrument.png")
![KghqZqGi_FlysEyeATASignals.png](KghqZqGi_FlysEyeATASignals.png
"KghqZqGi_FlysEyeATASignals.png")
![KghqZqGi_FlysEyeDetailedIBOB-Overview.png](KghqZqGi_FlysEyeDetailedIBOB-Overview.png
"KghqZqGi_FlysEyeDetailedIBOB-Overview.png")
![KghqZqGi_FlysEyeDetailedIBOB-PPC.png](KghqZqGi_FlysEyeDetailedIBOB-PPC.png
"KghqZqGi_FlysEyeDetailedIBOB-PPC.png")
![KghqZqGi_horsefly.png](KghqZqGi_horsefly.png
"KghqZqGi_horsefly.png")