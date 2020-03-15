## Getting Started

### Accounts and login info

  - Network (wifi): casper
  - Password: (Please check the white board)


\*Build machine: simech1 (simech1.ata.pvt or simech1.casper.pvt)

  - User Name: (Please check the white board)
  - Password: (Please check the white board)


The first thing you want to do after logging in is probably to create
your own folder under the home directory of casper and save your model
files & scripts here.
\=== Setting Up VNC === [Setting up VNC
sessions](2014_Workshop_Tutorials_VNC "wikilink")

### Getting tutorial materials

1.  The tutorial instructions are available on CASPER wiki's
    **[Tutorials](Tutorials "wikilink")** section.
2.  To get a copy of tutorials_devel which includes sample designs and
    code that you need for the tutorials, on casper's home directory, do
    **\>\>\> cp -r tutorials_devel *YOUR_OWN_DIRECTORY***

<!-- end list -->

The tutorials_devel repo is available on
[github](http://github.com/casper-astro/tutorials_devel). You can also
download a fresh copy from there (git clone).

</ol>

</li>

</ol>

### Starting Matlab & Simulink

1.  To get started, open a terminal and enter casper's home directory
    (/home/casper), type
    **\>\>\>./start_simulink**

</li>

<li>

After Matlab is open & all libraries loaded, change the Matlab default
path to your own directory. ([See screenshot
here](Media:Matlabstartup.png "wikilink"))

</li>

</ol>


\== Help for each tutorial ==

### ROACHs set up in the lab

  - There are 5 ROACHs in the room named 'roach1', 'roach2',...,
    'roach5', 4 of which ('roach2' to 'roach5') are connected to signal
    generators which will provide 800MHz clock. When they are powered
    up, you should be able to ping them on simech1.
  - The BOF file directory is at **/boffiles.roach1**


\=== Tutorial 1 (blink an LED & add two numbers) === [**Tutorial 1
Instruction**](Introduction_to_Simulink "wikilink")
\* This is a fairly simple design, you can probably easily build one
from scratch.

  - Compilation should only take a few minutes.


\=== Tutorial 2 (intro to 10GbE) ===

### Tutorial 3 (spectrometer)

### Tutorial 4 (pocket correlator)

### Tutorial 5 (FPGA & GPU)

  - The IP address of the 10GbE port on simech1 is **10.0.2.1** and is
    connected to the **port0** on **'roach4**'

  -