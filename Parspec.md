The “Parkes Spectrometer”, v1.0, was built by [Peter
McMahon](User:Pmcmahon "wikilink") for the Parkes Radio Telescope as an
evaluation design for a new multi-beam system. It is a dual
polarization, power spectrometer with a 1024 channel Polyphase Filter
Bank, using the CASPER IBOB hardware platform. A 30kHz readout rate
(i.e. 30,000 spectra per second) was targeted, and this necessitated the
use of 10Gbit/s Ethernet.

## Specifications

Each spectrometer:

<table>
<tbody>
<tr class="odd">
<td><p>Frequency channels:</p></td>
<td><p>1024 (2048 real samples per spectrum)</p></td>
</tr>
<tr class="even">
<td><p>Signal input:</p></td>
<td><p>5MHz - 400MHz <em>or</em> 400MHz - 800MHz <em>or</em> 800MHz - 1.2GHz</p>
<p>-20dBm to -10dBm (-15dBm nominal) 50Ohm SMA</p></td>
</tr>
<tr class="odd">
<td><p>Integration time:</p></td>
<td><p>Minimum: 5.12us (195kHz spectral dump rate) Maximum: 655us (1.5kHz spectral dump rate)</p></td>
</tr>
<tr class="even">
<td><p>Polyphase filter:</p></td>
<td><p>2 taps, Hamming window</p></td>
</tr>
<tr class="odd">
<td><p>Output:</p></td>
<td><p>Test mode: 100Mbit Ethernet. 32-bits per spectral bin. Observing mode: 10Gbit Ethernet. 8-bits per spectral bin.</p></td>
</tr>
</tbody>
</table>

Both spectrometers:

<table>
<tbody>
<tr class="odd">
<td><p>Clock input:</p></td>
<td><p>800MHz, 0dBm to +4dBm, 50Ohm SMA</p></td>
</tr>
<tr class="even">
<td><p>1PPS input:</p></td>
<td><p>0 to 3V pulse nominal (into 50Ohms) 2V minimum, 5V maximum. Optional.</p></td>
</tr>
<tr class="odd">
<td><p>Power input:</p></td>
<td><p>5V, 7A</p></td>
</tr>
<tr class="even">
<td><p>Mechanical:</p></td>
<td><p>1x IBOB and 1x iADC board on a 6U, 8HP plate</p></td>
</tr>
<tr class="odd">
<td><p>Control and monitor:</p></td>
<td><p>Set up accumulation and corresponding sync period. Set up IP addresses, ports, MAC addresses, and ARP table.</p>
<p>Set scaling: 18-bits, binary point at 12.</p>
<p>Set output bit selection.</p>
<p>Set ARM (optional).</p></td>
</tr>
</tbody>
</table>

## User Guide

The August 2008 version of the User Guide is available for
[download](Media:ParkesUserGuide.pdf "wikilink").

[Sample Processing Code for Gulp
Dumps](ParkesGulpProcessingCodeSample "wikilink")

## Download

The latest build of the Parkes spectrometer is available for
[download](Media:Parkes_redist_ug.zip "wikilink").

This download contains the Simulink models, the compiled bitstream (for
the LWIP-enabled version), the User Guide, and the sample C code for
processing gulp dumps from the Parspec.