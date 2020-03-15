<b>This page is under construction.</b>

-----

<div style="color:#B22222;font-size:115%">

![SAlbcgt9_casper_logo-1.png](SAlbcgt9_casper_logo-1.png
"SAlbcgt9_casper_logo-1.png")

<b>Tutorial 5: Heterogeneous Instrumentation Tutorial</b>

Authors: Michael Kandrashoff, [Jayanth
Chennamangalam](User:jayanth "wikilink") (Version 1)

Expected Completion Time: 4 hours

</div>

-----

## Audience

This tutorial is intended for those who are familiar with CASPER tools,
and understand CASPER-based design at the level of [Tutorial
2](Tutorial_10GbE "wikilink"), and who are also familiar with basic CUDA
programming in C.

## Introduction

In this tutorial, you will learn how to build an astronomical
signal-processing instrument - specifically, a polyphase filtering
spectrometer - using both FPGA and Graphics Processing Unit (GPU)
technologies. A typical heterogeneous instrument consists of three parts
- an ADC-FPGA system (an \<TODO: ADC\> and a ROACH, in this case), a
PC-based data-recording mechanism, and a backend processing system that
uses a GPU. Likewise, this tutorial is divided into three sections. In
the first section ([FPGA Design](#FPGA_Design "wikilink")), you will
build an FPGA design using Simulink and CASPER tools, in the second
section ([Data Acquisition](#Data_Acquisition "wikilink")), you will
learn how to capture data on a 10GbE link and record it on a PC, and in
the third section ([Polyphase Filter Bank
Spectrometer](#Polyphase_Filter_Bank_Spectrometer "wikilink")), you will
write CUDA kernels that will perform polyphase filtering and
spectrometry.

## Setup

Click here for [Complete information of Turorial Lab &
Setup](LOCATIONSandFILES "wikilink") at Casper Workshop 2011, Pune,
India. The lab at the workshop is pre-configured with the CASPER
libraries, Matlab and Xilinx tools. If you want to try this tutorial in
your lab, please refer the topics : H/W & S/W requirements , SET-UP of
Tutorials at WORKSHOP 2011 ,Compiling the Design & Programming on ROACH
FPGA and Locations & Files information for the WORKSHOP 2011 wherever
applicable in the link [Complete information of Turorial Lab &
Setup](LOCATIONSandFILES "wikilink").

You will need an NVIDIA CUDA-capable GPU with compute capability 2.x and
[CUDA Toolkit 4.0](http://developer.nvidia.com/cuda-toolkit-40). You
will also need the [PGPLOT](http://www.astro.caltech.edu/~tjp/pgplot/)
library.

## FPGA Design

For this tutorial, you will be using a Simulink design built around a
[10 Gb Ethernet Block](Ten_GbE "wikilink"). Theoretically, you should be
able to build such a design after the completion of [Tutorial
2](Tutorial_10GbE "wikilink"). However, for the sake of time and
convenience, included is a mdl and a bof file of a packet transmitter
designed by Aaron Parsons in the /casper/workshop/<EXT>_files folders
(both named tut5_transmitter.<ext>). Here is an outline of its
components:

![_Pack_Model.png](_Pack_Model.png "_Pack_Model.png")

**ten_GbE**: The 10Gb Ethernet Block. For details, go to Tutorial 2 or
the 10GbE info page (linked above).
**tx_dest_ip/port**: Registers holding the desired fabric IP/Port.
This is best configured using [Katcp](KATCP "wikilink").
**bram_data_msb/lsb**: BRAM's holding the data you wish to transmit.
Each BRAM holds 2^15 addresses of 32 bits of data.
**bram_data_codes**: BRAM holding transmission parameters, including
how many BRAM's to fill the ten_GbE block before transmission (ie: How
large the packet is).
**tx_enable**:Register holding a boolean value to determine if the
ten_GbE block is transmitting or not.
**bram_len**: Determines how many addresses your data encompasses. Each
address represents 64 bits of data.
**tx_efficiency_32_7**: This register takes an unsigned 7-bit number
as the number of 1/128's of the clock rate as the rate at which BRAM's
are emptied into the ten_GbE block. Therefore, this register determines
the data rate of the FPGA (eg: If the clock rate is 200MHz and the
tx_efficiency_32_7 is set to 89, then the data rate would be
\(64 bits \times .2 GHz \times 90/128 = 9Gb/s\))

## Data Acquisition

Now you will bridge the gap between the FPGA and the CPU. First you have
to configure the FPGA to transmit data. Using the design outlined in the
last section, set the **tx_effiency_32_7** block to 89 using
write_int within Katcp and set the **bram_len** to around 1000 or so.
This will send 8kB packets of data to the CPU at a rate of about 9Gb/s.

For actual astronomy, the most efficient framework for handling the data
being sent by the FPGA is a single program with several subroutines for
carrying the data to the CPU, copying the data into the processing unit,
then taking the data out of the processing unit and either writing them
to disk or transmitting them to another computer over a network, with
each of these routines running on a separate thread if not a separate
processor. For this tutorial, you will be using a receive program
written in C with two threads running simultaneously while a host thread
starts, stops, and cleans up after all of the data are gathered and
stored. You will be storing these data in 5 2GB files labeled "file0001"
through "file0005". The program is [here](Media:GPU_gather "wikilink")
and this part of the tutorial will proceed to highlight important
attributes of the program that should be included in any real-time, high
throughput data gathering application.

1.  **Ring Buffer**
    The [Buffer](http://en.wikipedia.org/wiki/Ring_buffer%7CRing) is
    critical if you don't wish to lose packets within your data-handling
    routine. It serves as a holding area for data to be held in-between
    processes. Its brilliance (not to mention its name) comes from the
    fact that it doesn't have an "end": it can be written to and read
    from continuously for indefinite periods of time. This is because
    the Ring Buffer is designed to allow read chunks of data to be
    overwritten. The problem at hand is a matter of how to synchronize
    the reads and writes such that chunks aren't read twice or
    overwritten before they can be read. This can be easily done in C
    using
    [semaphores](http://en.wikipedia.org/wiki/Semaphore_%28programming%29).
    Semaphores are objects that are part of the pthread.c library that
    act as adjustable counters which every thread can access and modify.
    However, it can only affect threads that you specify. When the
    counter becomes negative, the thread it affects waits for another
    thread to free it. For example, in the C code you will be using,
    there are two semaphores, one for the write thread and one for the
    read thread. When the write thread writes a chunk into the buffer,
    it lowers its semaphore while raising the semaphore of the read
    thread, allowing it to read another block of data. The buffer itself
    is an array of pointers with each pointer pointing to a chunk of
    data. While this may not be the quickest or most efficient form of a
    ring buffer, it is very illustrative for the purposes of this
    tutorial.

<!-- end list -->

1.  **Write Thread**
    The write thread takes the data from the [Interface
    Card](http://en.wikipedia.org/wiki/Network_Interface_Controller%7CNetwork)
    and copies it into the ring buffer.

<!-- end list -->

1.  **Read Thread**
    The read thread makes the filenames, makes the files, and writes
    data from the ring buffer into the files.

**Compiling and Running the Code**
This code is exceptionally easy to compile and run. All you need to do
is download the file and run your favorite compiler, such as gcc, making
sure to include the pthread library in the compilation (the flag
-lpthread in gcc, for example). Then just execute it and wait for the
files to be written.

## Polyphase Filter Bank Spectrometer

At this point, you will have a set of files, named 'file0000',
'file0001', 'file0002', and so on in numerical sequence, that contains
time domain data. The next step is to do the actual spectrometry.

A spectrometer is a mechanism that converts time domain data to the
frequency domain, outputting spectra at regular intervals of time. A
simple spectrometer is made up of a Discrete Fourier Transform (DFT) --
usually, a Fast Fourier Transform (FFT) -- operation performed on the
time series data, resulting in output spectra that may or may not be
added up (accumulated) for a given time duration, to increase the
signal-to-noise ratio. Such a basic spectrometer suffers from a couple
of inherent drawbacks of the DFT, namely, spectral leakage and
scalloping loss. The Polyphase Filter Bank (PFB) is a signal-processing
technique that reduces these drawbacks.

In a nutshell, what a PFB spectrometer does is this: Instead of taking
an *N*-point transform directly, a block of data of size *N x P = M* is
read, and multiplied point-by-point with a window function (in other
words, the data is 'weighted'). The shape of the window function
determines the shape of the single-bin frequency response. Since we wish
the single-bin frequency response to resemble a rectangular function as
much as possible, we choose its Fourier Transform pair, the sinc
function, as our window function. Once the multiplication is done, the
block of data is split into *P* subsets of length *N* each, and added
point-by-point. This array is then passed to a regular DFT routine to
get an *N*-point transform that exhibits less leakage. This is
graphically depicted in the figure below. For a more detailed background
on the PFB technique, see the [PFB
memo](The_Polyphase_Filter_Bank_Technique "wikilink").

![memo_pfb_polyphase.png](memo_pfb_polyphase.png
"memo_pfb_polyphase.png")

In this section of the tutorial, you will be given a skeleton CUDA/C
code that reads data from the input files, and plots the data from an
output memory buffer. The objective of this section of the tutorial is
to write CUDA kernel-related code, namely, kernel launch parameter
calculation, and the actual kernels that perform PFB, FFT, and
accumulation of spectra.

This code is for a general-purpose software that performs an 8-tap
polyphase filtering, with *N* channels, and some *S* sub-bands. For the
purpose of this tutorial, though, we will stick to *S = 1* and *N =
32768*.

The basic code flow is depicted below:

```


                                                                     Initialisation
                           +------------------+                      +--------------------------------------------+
                           |                  |                      |1. Get device properties                    |
                           |  Initialisation  |                      |2. Calculate kernel launch parameters       |
                           |                  |                      |3. Load filter coefficients to device memory|
                           +---------+--------+                      |4. Create FFT plan                          |
                                     |                               +--------------------------------------------+
             +-----------------------+
             |                       |
             |          +------------+------------+
             |          |                         |
             |          |  Copy time series data  |
             |          |   from host to device   |
             |          |                         |
             |          +------------+------------+
             |                       |
             |                       |
             |           +-----------+-----------+
             |           |                       |
             |           |       Perform         |
             |           |  polyphase filtering  |
             |           |                       |
             |           +-----------+-----------+
             |                       |
             |                       |
             |            +----------+----------+
             |            |                     |
             |            |      Perform        |
             |            |  Fourier Transform  |
             |            |                     |
             |            +----------+----------+
             |                       |
             |                       |
             |           +-----------+-----------+
             |           |                       |
             |           |  Accumulate spectrum  |
             |           |                       |
             |           +-----------+-----------+
             |                       |
             |                       |
             |        +--------------+--------------+
             |        |                             |
             |        |  Copy accumulated spectrum  |
             |        |     from host to device     |
             |        |                             |
             |        +--------------+--------------+
             |                       |
             |                       |
             +-----------------------+
```

### Directory Structure

Download the [problem
set](https://casper.berkeley.edu/wiki/images/e/e9/Casper2011_tut5_gpu_problem.tar.gz)
and the [solution
set](https://casper.berkeley.edu/wiki/images/5/5e/Casper2011_tut5_gpu_solution.tar.gz)
(given for reference).

<b> CASPER Workshop 2011:

1.  Please use the tarballs provided at /casper/trial/ instead of the
    ones above.
2.  Untar /casper/trial/casper2011_tut5_gpu_problem.tar.gz to the
    home directory.
      -
        cd /home/gmrt
        tar xzvf /casper/trial/casper2011_tut5_gpu_problem.tar.gz

</b>

Search for the string 'Task <X>' (where <X> = A, B, and so on, as given
below) in the problem set source files to see the tasks you need to do
(computing kernel launch parameters, writing the CUDA kernel code for
PFB, FFT and accumulation,
etc.).

<code>

`   bin/             : Directory in which the output binaries will be created`
`   tut5_fileread.cu : Data-file-reading routines`
`   tut5_fileread.h  : Header for data-file-reading routines`
`   tut5_kernels.cu  : CUDA kernels`
`   tut5_kernels.h   : Header for CUDA kernels`
`   tut5_main.cu     : Top-level file`
`   tut5_main.h      : Top-level header file`
`   tut5_plot.cu     : Plotting routines`
`   tut5_plot.h      : Header for plotting routines`
`   Makefile         : The makefile`
`   tut5_gencoeff.py : Python script to generate filter coefficients`

</code>

To run the solution set, or the code that you write, you need to
generate the polyphase filter coefficients file, by running the script
tut5_gencoeff.py. For usage information, run:

`tut5_gencoeff.py -h`

For the purpose of this tutorial, to generate an 8-tap filter for
32K-channel, single-sub-band operation, you would run the script as
follows:

`tut5_gencoeff.py -n 32768 -t 8 -b 1 -d float`

### Tasks

#### Task A. Initialisation

File: tut5_main.cu

The initialisation routine `Init()` performs all start-up related
operations. In addition to allocation of memory used by the various data
arrays, this routine does the following operations that you will code:

1.  Get device properties
      -
        `cudaError_t
        `[`cudaGetDeviceProperties`](http://developer.download.nvidia.com/compute/cuda/4_0/toolkit/docs/online/group__CUDART__DEVICE_g5aa4f47938af8276f08074d09b7d520c.html)`(struct
        cudaDeviceProp* prop, int device)`
          -
            This function populates the fields in the structure variable
            `prop` with device properties. The property we are
            interested in is an integer field named
            `maxThreadsPerBlock`, which contains the maximum number of
            threads a threadblock can have.
            You can use the `struct cudaDeviceProp` variable `stDevProp`
            that has been declared for you in `Init()`.
            For PCs with a single GPU, the device number is 0. Store the
            obtained value of maximum number of threads per block in the
            variable `iMaxThreadsPerBlock`.
2.  Calculate kernel launch parameters
      -
        Kernel launch parameters are usually CUDA structures of type
        `dim3` that tell the GPU the number of threads per block and the
        number of blocks per grid to use when launching the kernel. It
        also specifies the layout of the block and grid. For example,
        here is how you create a *M*x*N*x*P* threadblock:
          -
            <code>
            dim3 dimBlock;
            ...
            dimBlock.x = M;
            dimBlock.y = N;
            dimBlock.z = P;
            </code>
        For this spectrometer, the simplest layout is a one-dimensional
        threadblock, having a length equal to the number of points in
        the transform, `N`. If the number of points in the transform is
        more than `cudaDeviceProp::maxThreadsPerBlock`, then we need to
        set the length to the maximum allowed value, and use multiple
        such blocks, as shown below, for the kernel launch parameters
        for the PFB kernel:
          -
            <code>
            g_dimBPFB.x = iMaxThreadsPerBlock;
            g_dimBPFB.y = 1;
            g_dimBFB.z = 1;
            g_dimGPFB.x = g_iNFFT / dimBlock.x;
            g_dimGPFB.y = 1;
            </code>
            You need to do the same for the kernel launch parameters for
            the accumulation kernel.
        `cudaDeviceProp::maxThreadsPerBlock` is always a power of 2. The
        assumption in this piece of code is that the number of points in
        the transform, `N` is also a power of 2, and that `N` \>
        `cudaDeviceProp::maxThreadsPerBlock`.
3.  Load filter coefficients to device memory
      -
        `cudaError_t
        `[`cudaMemcpy`](http://developer.download.nvidia.com/compute/cuda/4_0/toolkit/docs/online/group__CUDART__MEMORY_g48efa06b81cc031b2aa6fdc2e9930741.html#g48efa06b81cc031b2aa6fdc2e9930741)`(void*
        dst, const void* src, size_t count, enum cudaMemcpyKind kind)`
          -
            Loading the filter coefficients to device memory is a
            regular host-to-device memory copy operation, and just
            involves an invocation of this function, with `kind` being
            `cudaMemcpyHostToDevice`.
            The destination buffer is `g_pfPFBCoeff_d`, the source
            buffer is `g_pfPFBCoeff`, and the count, in bytes, is
            calculated as `g_iNTaps * g_iNFFT * sizeof(float)`.
4.  Create FFT plan
      -
        `cufftResult
        `[`cufftPlanMany`](http://developer.download.nvidia.com/compute/DevZone/docs/html/CUDALibraries/doc/CUFFT_Library.pdf)`(cufftHandle
        *plan, int rank, int *n, int *inembed, int istride, int idist,
        int *onembed, int ostride, int odist, cufftType type, int
        batch)`
          -
            This function -- a Beta feature of the CUFFT 4.0 library --
            is used to create an FFT plan that enables multiple Fourier
            Transforms to be performed simultaneously. A brief
            description of some of the arguments is given below.
              - `rank` is the dimension of the transform
              - `n` is the number of points in the FFT
              - `inembed` is the storage dimension of the input data,
                which, in this case, is equal to the number of points in
                the FFT
              - `istride` is the distance between two successive input
                elements. In our case, the data is packed thus:
                ![Gpu_tutorial_input_data_format.gif](Gpu_tutorial_input_data_format.gif
                "Gpu_tutorial_input_data_format.gif")
            <!-- end list -->
              -

                  -
                    Here, *S1* to *Sn* are *n* sub-bands, whose data is
                    packed in a completely interleaved fashion. One
                    'element' is one complex time sample, consisting of
                    both the real and imaginary parts. The distance
                    between two such successive elements is *n* times
                    the number of polarisations (2), or 2*n*.
            <!-- end list -->
              - `idist` is the distance between the first elements of
                two consecutive batches in the input data. For the
                *n*-sub-band data shown above, `cufftPlanMany` creates
                plans to perform 2*n* (number of polarisations times the
                number of sub-bands) FFTs in parallel. Each FFT
                operation is a 'batch', so that the distance between the
                first elements of two consecutive batches would just one
                complex time sample.
              - `onembed` is similar to `inembed`, for the output data.
              - `ostride` is similar to `istride`, for the output data.
              - `odist` is similar to `idist`, for the output data.
              - `type` is the kind of Fourier Transform to be performed.
                The only supported type, which meets our requirements,
                is `CUFFT_C2C`, the complex-to-complex Fourier
                Transform.
              - `batch` is the number of FFTs performed in parallel,
                which is 2*n*.

#### Task B. Copy Time Series Data from Host to Device

File: tut5_fileread.cu

This task is already done for you.

`cudaError_t
`[`cudaMemcpy`](http://developer.download.nvidia.com/compute/cuda/4_0/toolkit/docs/online/group__CUDART__MEMORY_g48efa06b81cc031b2aa6fdc2e9930741.html#g48efa06b81cc031b2aa6fdc2e9930741)`(void*
dst, const void* src, size_t count, enum cudaMemcpyKind kind)`

  -
    Copying time series data to device memory is a regular
    host-to-device memory copy operation, and just involves an
    invocation of this function, with `kind` being
    `cudaMemcpyHostToDevice`.

#### Task C. Perform Polyphase Filtering

File: tut5_kernels.cu

In this section, you write code for an 8-tap polyphase filter. This
function is of the following
form.

<code>

`   __global__ void DoPFB(char4 *pc4Data, float4 *pf4FFTIn, float *pfPFBCoeff);`

</code>

The input and output data are of special CUDA data types. As the name
implies, `char4` is a `struct` that encapsulates four `char` variables,
named `x`, `y`, `z`, and `w`. For example, `pc4Data->x` gives you the
first `char` and so on. `float4` is of similar structure, encapsulating
floating-point variables.

Since our input data is packed as shown in the figure in Task A.4.,
`pc4Data->x` will contain \(Re(X)\), `pc4Data->y` will contain
\(Im(X)\), `pc4Data->z` will contain \(Re(Y)\), and `pc4Data->w` will
contain \(Im(Y)\).

The first step in writing any CUDA kernel is calucating the thread ID.
Since we are using one-dimensional threadblocks in a one-dimensional
grid, the thread ID calculation is as follows.

<code>

`   int i = (blockIdx.x * blockDim.x) + threadIdx.x;`

</code>

Since we are performing an *N*-point transform, the input to the PFB
function is of length *N* x *P*, where the number of taps, *P* = 8, in
this case. We need the value of *N* in the kernel for indexing into the
data arrays. There are two ways to do this: copy the value of N into
device memory prior to invoking the kernel and use it here, or, as has
been done in the solution set, compute it on the fly. The kernel launch
parameters have been selected such that the dimension of a threadblock
times the dimension of the grid gives you *N*, as shown below.

<code>

`   int iNFFT = (gridDim.x * blockDim.x);`

</code>

We need some memory to hold the output of the PFB operation, and the
best data type that we can use in this case is a `float4` -
floating-point, because the next stage (CUFFT) requires that data type
as input, and specifically `float4` because each time sample, as
described before, is composed of real and imaginary values for both X
and Y polarisations. One thing to note is that this variable needs to be
declared using a CUDA constructor to ensure proper alignment.

<code>

`   float4 f4PFBOut = make_float4(0.0, 0.0, 0.0, 0.0);`

</code>

The PFB algorithm is as follows, in pseudo code.

<code>

`   for each tap`
`       compute index into data arrays`
`       out_re(x) += in_re(x) * coefficient`
`       out_im(x) += in_im(x) * coefficient`
`       out_re(y) += in_re(y) * coefficient`
`       out_im(y) += in_im(y) * coefficient`

</code>

Here, `coefficient` is given in `pfPFBCoeff`. For optimisation, each
coefficient repeats 4 times, so that even though the index is
incremented within the loop, the coefficient is the same for all four
multiplications.

#### Task D. Perform Fourier Transform

File: tut5_fileread.cu

`cufftResult
`[`cufftExecC2C`](http://developer.download.nvidia.com/compute/DevZone/docs/html/CUDALibraries/doc/CUFFT_Library.pdf)`(cufftHandle
plan, cufftComplex *idata, cufftComplex *odata, int direction)`

  -
    This function executes all the single-precision complex-to-complex
    Fourier Transforms in parallel.

#### Task E. Accumulate Spectrum

File: tut5_kernels.cu

The kernel you write should perform the following computations, and add
these values to corresponding accumulators.

  - \(A = Re^2(X) + Im^2(X)\)
  - \(B = Re^2(Y) + Im^2(Y)\)
  - \(C = Re(XY^*) = Re(X) Re(Y) + Im(X) Im(Y)\)
  - \(D = Im(XY^*) = Im(X) Re(Y) - Re(X) Im(Y)\)

Here, A and B are the powers in X and Y polarisations, respectively. The
Stokes parameters of the signal can (later, offline) be calculated from
these four values as follows:

\(I = A + B\)

\(Q = A - B\)

\(U = 2C\)

\(V = 2D\)

For writing the kernel, follow the general instructions given in Task C.
The kernel is of the
form:

<code>

`   __global__ void Accumulate(float4 *pf4FFTOut, float4 *pf4SumStokes);`

</code>

#### Task F. Copy Accumulated Spectrum from Host to Device

File: tut5_main.cu

`cudaError_t
`[`cudaMemcpy`](http://developer.download.nvidia.com/compute/cuda/4_0/toolkit/docs/online/group__CUDART__MEMORY_g48efa06b81cc031b2aa6fdc2e9930741.html#g48efa06b81cc031b2aa6fdc2e9930741)`(void*
dst, const void* src, size_t count, enum cudaMemcpyKind kind)`

  -
    Copying the computed spectra back to device memory is a regular
    device-to-host memory copy operation, and just involves an
    invocation of this function, with `kind` being
    `cudaMemcpyDeviceToHost`.

### Running the Spectrometer

To compile the code that you have written, or to compile the solution
set code, just type `make` at the command prompt. Now you should have a
binary named `tut5` in the `bin` directory. For usage, type:

`bin/tut5 -h`

As an example, for single-sub-band, 32768-channel operation, run the
program as follows:

`bin/tut5 -b 1 -n 32768 -p`

## Conclusion

By the end of this tutorial, you would have learnt how to construct a
heterogeneous astronomical signal processing instrument that uses an
FPGA design to packetise time domain data and send it to a PC over
10GbE, acquire the data on the PC, and generate polyphase-filtered
spectra.