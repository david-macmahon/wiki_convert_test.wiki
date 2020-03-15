If you are new to CASPER tools, check out our **Guide to [Interacting
with CASPER
Instruments](Interacting_with_CASPER_Instruments "wikilink")**.

##### Board Control

  - [TinySHell](TinySHell "wikilink") - for interacting with IBOBs.
  - [BORPH](BORPH "wikilink") - for interacting with BEE2s and ROACHes.
  - [Corr](Corr "wikilink") - for interacting with BEE2s and ROACHes.

##### Data Plotting

  - [matplotlib](http://matplotlib.sourceforge.net) - a 2D plotting
    library for Python. (also on
    [wikipedia](http://en.wikipedia.org/wiki/Matplotlib))

<!-- end list -->

  - [Grace](http://plasma-gate.weizmann.ac.il/Grace/) - a 2D plotting
    library for C. (also on
    [wikipedia](http://en.wikipedia.org/wiki/Grace_\(plotting_tool\)))

##### Instrument Design

  - [Adding Custom Software](Adding_Custom_Software "wikilink") to FPGA
    designs using bee_xps toolflow.

##### Data Exchange Protocal

  - [SPEAD](SPEAD "wikilink"): Streaming Protocol for Exchanging
    Astronomical Data

##### Data Analysis

  - [PSRDADA](http://psrdada.sourceforge.net) is an Open Source software
    project to support the development of distributed systems for data
    acquisition and analysis.

<!-- end list -->

  - [MIRIAD-Ruby](http://miriad.rubyforge.org) allows for reading and
    writing MIRIAD UV datasets with Ruby. It is *very* easy to install
    and use, and it is fully self-contained -- you DO NOT NEED TO HAVE
    MIRIAD INSTALLED on your computer (or BEE) to use MIRIAD-Ruby\!

<!-- end list -->

  - [HASHPIPE](https://github.com/david-macmahon/hashpipe.git) is High
    Availibility Shared Pipeline Engine. Hashpipe is usually used to
    move data through an X engine running on a CPU and GPU. It handles
    collecting packets from multiple F engines through a NIC,
    re-ordering the data and converting it to a type appropriate for
    processing on GPU. It then sends data from the system RAM to the GPU
    RAM and calls the xGPU code which performs the X operation on the
    inputs provided. After correlation hashpipe copies the output of the
    CUDA X-engine (xGPU), reorders/re-interprets the data and sends the
    data to a catcher machine which handles further accumulation, data
    aggregation and save the data to disc. For easy understand how does
    hashpipe works and how can you write your own code for your
    application, you can find several simple tutorials in here:
    [demo1](https://github.com/SparkePei/demo1_hashpipe)
    [demo2](https://github.com/SparkePei/demo2_hashpipe).

##### Uncategorized

  - [Aaron Parsons' Python control
    scripts/modules](http://setiathome.ssl.berkeley.edu/~aparsons/python/index.html)
  - [Some functions for setting values in split 32-bit registers (2
    KB)](http://casper.berkeley.edu/software/setbits.tar.gz)
  - [32-point polyphase filter bank implementation in .zip format (82
    KB)](http://casper.berkeley.edu/software/sim_pfb_32-1.01.zip)
  - [MediaWiki Upload Scripts](MediaWiki_Upload_Scripts "wikilink")

__NOTOC__