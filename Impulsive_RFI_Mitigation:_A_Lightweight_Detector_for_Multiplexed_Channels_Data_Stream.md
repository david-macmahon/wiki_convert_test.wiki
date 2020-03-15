## Summary

This block suppresses impulsive broadband RFI in a waveform. This block
is based on a detector (mean estimator, strong pulses detector and weak
pulses detector) and a data replacer that swaps corrupted samples by
zeros or random data. This was originally intended for ground-based
radar RFI corrupting observations in the HI red-shifted band (1.2-1.4
GHz) but it could be configured for other time-domain signature RFI.

## Attached documents

Uncompressing this [tgz
archive](:File:impulse_detector.tar.gz "wikilink") provides the
following directory
tree:

`impulse_detector`
` ├ scripts                  : matlab script to generate and plot synthetic RFIs in the time-multiplexed format used by streaming interfaces.`
` ├ data                     : simulation input dataset placeholder`
` │  ├ I_18bits_0064chan.mat : 18-bit Real/Imaginary parts of a complex-64-interleaved-channel data stream generated by ../scripts/gen_and_plot.m`
` │  ├ Q_18bits_0064chan.mat`
` │  └ README.txt`
` ├ common.slx               : Lib for low-level primitives used in this design`
` ├ RFI_USN_lib.slx          : Lib for this RFI mitigation module`
` └ RFI_module_sim.slx       : Simulation workbench that feed data from ./data into an instance of RFI_USN_lib/RFI_module`

Start with Matlab in impulse_detector/scripts/ and run gen_and_plot.m
Then move to impulse_detector to open the RFI_module_sim.slx Simulink
model and run simulation.

## Module setting and configuration

The mask allows user to change the following parameters before
synthesis:

  - Data Width: bus size for both the real or imaginary parts of the
    input streams
  - Number of Multiplexed Channels
  - Width of Dilation: the number of samples before and after detection
    that must be replaced to ensure that the weak rising and falling
    edges of RFI are taken care of.

Once the bitstream is loaded in the FPGA, the following registers
implementing one-bit controls should be used:

  - ON/OFF:

` 1: (ON) Apply RFI detection and replacement`
` 0: (OFF) Leave the data stream untainted.`
` This can be set anytime during runtime.`
` `

  - Mode
(Zeros/random):

` The corrupted data is replaced by zeros or by random data.`
` 1: Zero's can be useful to have a look at what is processed.`
` 0: Random samples (that follow the sigma of the current channel) will preserve system temperature power and prevent discontinuities to make further processing unpredictable.`
` This can be set anytime during runtime.`
` `

  - Clear:

` Set and clear this bit (0->1->0) for at least a few thousand samples (per channels) when the analog levels have reached their steady states.`
` This is meant to tell the RFI module what power level to start to follow.`

## Ressource Usage (18-bit data, 64 channels)

`=========================================================================`
`*                            Design Summary                             *`
`=========================================================================  `

`Top Level Output File Name         : rfi_module_64chan_18bit_core.ngc`

`Primitive and Black Box Usage:`
`------------------------------`
`# BELS                             : 1077`
`#      GND                         : 23`
`#      INV                         : 10`
`#      LUT1                        : 80`
`#      LUT2                        : 266`
`#      LUT3                        : 34`
`#      LUT4                        : 105`
`#      LUT5                        : 8`
`#      LUT6                        : 9`
`#      MUXCY                       : 273`
`#      VCC                         : 22`
`#       XORCY                       : 247`
`# FlipFlops/Latches                : 1730`
`#      FDE                         : 1292`
`#      FDRE                        : 395`
`#      FDSE                        : 43`
`# RAMS                             : 8`
`#      RAMB18E1                    : 3`
`#      RAMB36E1                    : 5`
`# Shift Registers                  : 1092`
`#      SRL16E                      : 1053`
`#      SRLC16E                     : 39`
`# DSPs                             : 7`
`#      DSP48E1                     : 7 `

`Device utilization summary:`
`---------------------------`

`Selected Device : 6vsx475tff1759-1 `


`Slice Logic Utilization: `
`Number of Slice Registers:            1730  out of  595200     0%  `
`Number of Slice LUTs:                 1604  out of  297600     0%  `
`   Number used as Logic:               512  out of  297600     0%  `
`   Number used as Memory:             1092  out of  122240     0%  `
`      Number used as SRL:             1092`

`Slice Logic Distribution: `
` Number of LUT Flip Flop pairs used:   2073`
`   Number with an unused Flip Flop:     343  out of   2073    16%  `
`   Number with an unused LUT:           469  out of   2073    22%  `
`   Number of fully used LUT-FF pairs:  1261  out of   2073    60%  `
`   Number of unique control sets:         2`

`IO Utilization: `
` Number of IOs:                          79`
` Number of bonded IOBs:                   0  out of    840     0%  `

`Specific Feature Utilization:`
` Number of Block RAM/FIFO:                7  out of   1064     0%  `
`    Number using Block RAM only:          7`
` Number of DSP48E1s:                      7  out of   2016     0%  `

## Timing Report

Fmax = 187.5 MHz

## Implementation

Edit in Progress

Collaboration with WVU, GBO and BLT (Richard Prestage, Jason Ray, Luke
Hawkins, Nickj Joslyn, Greg Hellbourg, David MacMahon, Ryan S. Lynch) to
test the integration of 2x8 instances of this unit to process

  - 512 channels over a bandwidth of 1.5 GHz (2 polarization):
    c1500x0512
  - 64 channels over a bandwidth of 1.5 GHz (2 polarization): c1500x0064

## Tests on Sky data

Edit in Progress

## Contact

This Simulink implementation was produced by Jessica Masson
([Engineering student @ ENSEA](http://www.ensea.fr%7CElectrical)),
And based on \[1, p.107-122\] and \[2\]

Contact Cedric Viou (Cedric.Viou @ obs-nancay.fr) for support.

[Station de Radioastronomie de Nançay](http://www.obs-nancay.fr)

## References

\[1\] Cedric Dumez-Viou, "Radioastronomical sources restoration from
hostile radioelectric environment: Implementation of real-time detectors
for dynamic spectra analysis," (Doctoral dissertation) Sciences de
l'ingénieur \[physics\], Université d'Orléans, 2007, French.
[tel-00319939](https://tel.archives-ouvertes.fr/tel-00319939)

\[2\] Cedric Dumez-Viou, Rodolphe Weber, Philippe Ravier, "Multi-Level
Pre-Correlation RFI Flagging for Real-Time Implementation on UniBoard,"
Journal of Astronomical Instrumentation, World Scientific Publishing,
2016, 05 (04), pp.UNSP 1641019.
[〈10.1142/S2251171716410191〉](http://dx.doi.org/10.1142/S2251171716410191).
[〈insu-01551614〉](https://hal-insu.archives-ouvertes.fr/insu-01551614)