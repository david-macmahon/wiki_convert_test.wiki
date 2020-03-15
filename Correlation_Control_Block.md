**Block:** Correlation Control Block (`CCB`)
**Block Author**: Kaushal D. Buch, GMRT, India
**Document Author**: Kaushal D. Buch, GMRT, India

## Summary

Correlation control block takes a pair of uncorrelated digital noise
sources in the input and generates a pair of output noise with
correlation. The amount of correlation can be selected from a set of
pre-defined values. This block is an extension to the Gaussian Random
Number Generator block in the CASPER library
(https://casper.berkeley.edu/wiki/Gaussian_Random_Number_Gen)

## Ports

<table>
<thead>
<tr class="header">
<th><p>Port</p></th>
<th><p>Dir</p></th>
<th><p>Data Type</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>noise_in1 to noise_in4</p></td>
<td><p>IN</p></td>
<td><p>8-bit signed</p></td>
<td><p>Four uncorrelated streams from the output of the Gaussian Random Number Generator.</p></td>
</tr>
<tr class="even">
<td><p>noise_in5 to noise_in8</p></td>
<td><p>IN</p></td>
<td><p>8-bit signed</p></td>
<td><p>Four uncorrelated streams from the output of the Gaussian Random Number Generator.</p></td>
</tr>
<tr class="odd">
<td><p>corr_sel_in</p></td>
<td><p>IN</p></td>
<td><p>3-bit unsigned</p></td>
<td><p>Selection of the amount of correlation coefficient at the output.</p>
<p><code>Selection -</code><br />
<code>0 - uncorrelated (~0%)</code><br />
<code>1 - 5% correlation</code><br />
<code>2 - 10% correlation</code><br />
<code>3 - 20% correlation</code><br />
<code>4 - 50% correlation</code><br />
<code>5 - 100% correlation</code></p></td>
</tr>
<tr class="even">
<td><p>corr_noise_out1 to corr_noise_out4</p></td>
<td><p>OUT</p></td>
<td><p>8-bit signed (Fix8_7)</p></td>
<td><p>Four streams of output digital noise.</p></td>
</tr>
<tr class="odd">
<td><p>corr_noise_out5 to corr_noise_out8</p></td>
<td><p>OUT</p></td>
<td><p>8-bit signed (Fix8_7)</p></td>
<td><p>Four streams of output digital noise.</p></td>
</tr>
<tr class="even">
</tr>
</tbody>
</table>

## Description

Correlation Control Block(CCB) is an extension to the existing library
block called Gaussian Random Number Generator (GRNG). CCB can be used
along with GRNG block to get variable correlation between two input
noise channels.

The correlation control block uses an uncorrelated noise source whose
coupling to the two input channels is varied to control the correlation.
By varying the ratio of the variance of common noise source (Pc) to the
variance of input channels (P1 and P2) we get the correlation
coefficient as Pc / (P+Pc) (Note: We assume that P1 = P2 = P, i.e.
components from input channels have same variance).

Currently, there is a facility to select the following values of
correlation through software register - 0% (uncorrelated), 5%, 10%, 20%,
50% and 100% (correlated).

## Test Results

The variable correlation digital noise source design was tested with the
GRNG for a 300MHz BW PoCo with 0.89s integration on ROACH.

[Category:Block Documentation](Category:Block_Documentation "wikilink")