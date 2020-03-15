**Block:** Real-sampled Biplex FFT (with output demuxed by 2)
(`fft_biplex_real_2x`)
**Block Author**: Aaron Parsons
**Block Maintainer**: Andrew Martens
**Document Author**: Aaron Parsons, Andrew Martens

## Summary

Computes the real-sampled Fast Fourier Transform using the standard
Hermitian conjugation trick to use a complex core to transform a two
real streams. Thus, a biplex core (which can do 2 complex FFTs) can
transform 4 real streams. Twiddle factor, and other logic sharing,
allows multiples of 4 input streams to be processed simultaneously with
minimal resource increases. Only positive frequencies are output
(negative frequencies are the mirror images of their positive
counterparts). Data is output in normal frequency order, meaning that
channel 0 (corresponding to DC) is output first, followed by channel 1,
on up to channel \(2^{N-1}-1\). Real inputs 0 and 2 share one output
port (with the data for 0 coming first, then the data for 2), likewise
for inputs 1 and 3, and so on.

Please note that this documentation refers to the latest version of this
block and may not be valid for older versions, please look in the
history for older versions of this documentation.

## Mask Parameters

<table>
<thead>
<tr class="header">
<th><p>Parameter</p></th>
<th><p>Variable</p></th>
<th><p>Description</p></th>
<th><p>Recommended Value</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Number simultaneous inputs (4*?)</p></td>
<td><p>n_inputs</p></td>
<td><p>The number of inputs the FFT is to process as a multiple of 4.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Size of FFT: (2^?)</p></td>
<td><p>FFTSize</p></td>
<td><p>The number of channels computed in the complex FFT core. The number of channels output for each real stream is half of this.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Input bit width</p></td>
<td><p>input_bit_width</p></td>
<td><p>The number of bits in each real and imaginary sample as they are input to the FFT. If bit growth is not chosen, each FFT stage will round numbers back down to this number of bits after performing a butterfly computation. If bit growth is chosen, the number of bits will increase by one with every FFT stage up to the maximum specified.</p></td>
<td><p>To make optimal use of BRAMs =&gt;<br />
18<br />
For low FFT noise =&gt;<br />
25<br />
</p></td>
</tr>
<tr class="even">
<td><p>Input binary point</p></td>
<td><p>bin_pt</p></td>
<td><p>The position of the binary point in the input data</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Coefficient Bit Width</p></td>
<td><p>coeff_bit_width</p></td>
<td><p>The number of bits used in the real and imaginary part of the twiddle factors at each stage.</p></td>
<td><p>18</p></td>
</tr>
<tr class="even">
<td><p>Asynchronous operation</p></td>
<td><p>async</p></td>
<td><p>Whether valid data is input on every clock cycle or is flagged via the en input port.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Quantization Behavior</p></td>
<td><p>quantization</p></td>
<td><p>Specifies the rounding behaviour used at the end of each twiddle and butterfly computation to return to the number of bits if bit growth is not enabled or to keep the number of bits at the maximum specified.</p></td>
<td><p>NOT Truncate.</p></td>
</tr>
<tr class="even">
<td><p>Overflow Behavior</p></td>
<td><p>overflow</p></td>
<td><p>Indicates the behaviour of the FFT core when the value of a sample exceeds what can be expressed in the specified bit width.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Add Latency</p></td>
<td><p>add_latency</p></td>
<td><p>Latency through adders in the FFT.</p></td>
<td><p>1</p></td>
</tr>
<tr class="even">
<td><p>Mult Latency</p></td>
<td><p>mult_latency</p></td>
<td><p>Latency through multipliers in the FFT.</p></td>
<td><p>2</p></td>
</tr>
<tr class="odd">
<td><p>BRAM Latency</p></td>
<td><p>bram_latency</p></td>
<td><p>Latency through BRAM in the FFT.</p></td>
<td><p>2 For designs aimed at &gt; 200MHz =&gt; 3</p></td>
</tr>
<tr class="even">
<td><p>Convert Latency</p></td>
<td><p>conv_latency</p></td>
<td><p>Latency through blocks used to reduce bit widths after twiddle and butterfly stages.</p></td>
<td><p>1 For designs aimed at &gt; 180Mhz =&gt; 2</p></td>
</tr>
<tr class="odd">
<td><p>Number bits above which to store stage's coefficients in BRAM (2^? bits)</p></td>
<td><p>coeffs_bit_limit</p></td>
<td><p>Determines the threshold at which the twiddle coefficients in a stage are stored in BRAM. Below this threshold distributed RAM is used.</p></td>
<td><p>8 (ensures at least 2^8=256 bits out of 18432 bits of BRAM used)</p></td>
</tr>
<tr class="even">
<td><p>Number bits above which to implement stage's delays in BRAM (2^? bits)</p></td>
<td><p>delays_bit_limit</p></td>
<td><p>Determines the threshold at which data delays in a stage are stored in BRAM. Below this threshold distributed RAM is used.</p></td>
<td><p>8 (ensures at least 2^8=256 bits out of 18432 bits of BRAM used)</p></td>
</tr>
<tr class="odd">
<td><p>BRAM sharing in coeff storage</p></td>
<td><p>coeff_sharing</p></td>
<td><p>Real and imaginary components of twiddle factors can be generated from the same set of coefficients, reducing BRAM use at the cost of some logic.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Store a fraction of coeff factors where useful</p></td>
<td><p>coeff_decimation</p></td>
<td><p>The full set of twiddle factors can be generated from a smaller set, reducing BRAM use at the cost of the some logic.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Maximum fanout</p></td>
<td><p>max_fanout</p></td>
<td><p>The maximum fanout the twiddle factors are allowed to experience between where they are generated and when they are multiplied with the data stream. As the coefficients are shared, large fanout can occur which can affect maximum timing achievable. Decreasing the maximum fanout allowed should increase possible performance at the expense of some logic.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Multiplier specification (0=core, 1=embedded, 2=behavioural) (left=1st stage)</p></td>
<td><p>mult_spec</p></td>
<td><p>Array of values allowing exact specification of how multipliers are implemented at each stage. A single value indicates all multipliers be implemented in the same way.</p></td>
<td><p>2 (behavioral HDL) for each stage</p></td>
</tr>
<tr class="odd">
<td><p>Bit growth instead of shifting</p></td>
<td><p>bit_growth</p></td>
<td><p>Bit growth at every stage in the FFT can result in overflows which affect data quality. This can be prevented by dividing the data by two on the output of every stage, or by increasing the number of bits in the data stream by one bit. Shifting decreases the dynamic range and possible data quality whereas bit growth increases the resource requirements.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Max bits to growth to</p></td>
<td><p>max_bits</p></td>
<td><p>The maximum number of bits to increase the data path to when the bit growth option is chosen. Shifting is used for FFT stages after this.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Hardcode shift schedule</p></td>
<td><p>hardcode_shifts</p></td>
<td><p>When shifting to prevent overflow, use a fixed shifting schedule. This uses less logic and increases performance when compared to using a dynamic shift schedule.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Shift schedule</p></td>
<td><p>shift_schedule</p></td>
<td><p>When using a fixed shift schedule, use the shift schedule specified. A '1' at position M in the array indicates a shift for the M'th FFT stage, a '0' indicates no shift.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>DSP48 adders in butterfly</p></td>
<td><p>dsp48_adders</p></td>
<td><p>The butterfly operation at each stage consists of two adders and two subtracters that can be implemented using DSP48 units instead of logic.</p></td>
<td><p>on (enabled) to reduce logic use.</p></td>
</tr>
<tr class="even">
</tr>
</tbody>
</table>

## Ports

| Port      | Dir | Data Type                                                           | Description                                                                                                                                                                                                                                                                                                                   | Recommended Use                                                       |
| --------- | --- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| sync      | in  | Boolean                                                             | sync is used to indicate the last data word of a frame of input data. When the block is in asynchronous operating mode an active signal is aligned with en being active. When the block is in synchronous operating mode, a an active pulse is aligned with the clock cycle before the first valid data of a new input frame. | Ensure the sync period complies with the memo describing correct use. |
| shift     | in  | Unsigned                                                            | Sets the shifting schedule through the FFT to prevent overflow. Bit 0 specifies the behavior of stage 0, bit 1 of stage 1, and so on. If a stage is set to shift (with bit = 1), then every sample is divided by 2 at the output of that stage.                                                                               |                                                                       |
| pol       | in  | Signed consisting of one (Input Bit Width) width signals per input. | The time-domain stream(s) to be channelised.                                                                                                                                                                                                                                                                                  | Data amplitude should not exceed 0.5 (divide data by 2 pre-FFT)       |
| en        | in  | Boolean                                                             | When asynchronous operation is chosen, this port indicates that valid input data is available on all input data ports.                                                                                                                                                                                                        |                                                                       |
| sync_out | out | Boolean                                                             | Indicates that data out will be valid next clock cycle when in synchronous mode, or when dvalid is next active.                                                                                                                                                                                                               |                                                                       |
| pol_out  | out | Inherited                                                           | The frequency channels.                                                                                                                                                                                                                                                                                                       |                                                                       |
| of        | out | Unsigned, one bit per 4 inputs                                      | Indication of internal arithmetic overflow. Not time aligned with data. The most significant bit is the flag for pol0_in, pol1_in, pol2_in and pol3_in etc.                                                                                                                                                               |                                                                       |
| dvalid    | out | Boolean                                                             | Indicates that valid data is available on all output data ports.                                                                                                                                                                                                                                                              |                                                                       |

## Description

Computes the real-sampled Fast Fourier Transform using the standard
Hermitian conjugation trick to use a complex core to transform a two
real streams. Thus, a biplex core (which can do 2 complex FFTs) can
transform 4 real streams. Twiddle factor, and other logic sharing,
allows multiples of 4 input streams to be processed simultaneously with
minimal resource increases. Only positive frequencies are output
(negative frequencies are the mirror images of their positive
counterparts). Data is output in normal frequency order, meaning that
channel 0 (corresponding to DC) is output first, followed by channel 1,
on up to channel \(2^{N-1}-1\). Real inputs 0 and 2 share one output
port (with the data for 0 coming first, then the data for 2), likewise
for inputs 1 and 3, and so on.

[Category:Block Documentation](Category:Block_Documentation "wikilink")