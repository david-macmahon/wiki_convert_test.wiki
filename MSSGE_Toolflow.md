The MSSGE toolflow (short for **M**atlab/**S**imulink/**S**ystem
**G**enerator/**E**DK) is the platform for FPGA-based CASPER
development, which stitches together several design and implementation
environments.

It is better known as the *bee_xps* toolflow, which was developed at
the [Berkeley Wireless Research Center
(BWRC)](http://bwrc.eecs.berkeley.edu/) as a high-level design tool for
the BEE and BEE2 platforms. We have extended it to work with all other
[CASPER boards](Hardware#Processing_Boards "wikilink") as well. It
provides a graphical Matlab/Simulink design environment using the Xilinx
System Generator Toolbox, and abstracts the Xilinx implementation
details behind a one-click compile interface.

For installation instructions, see the [MSSGE Toolflow
Setup](MSSGE_Toolflow_Setup "wikilink") page.

## Components

### Matlab

[Matlab](http://www.mathworks.com/products/matlab/) provides a
scriptable back-end for Simulink. All [mask
scripts](Simulink_Masks#Mask_Scripts "wikilink") are written in the
Matlab language.

### Simulink

[Simulink](http://www.mathworks.com/products/simulink/) serves as both a
schematic capture tool and a design simulation environment for system
models targeted for CASPER FPGA boards.

### System Generator

[System Generator](http://www.xilinx.com/tools/sysgen.htm) translates
Simulink schematics into HDL code (either VHDL or Verilog) during design
compilation. It also enables design simulation from within the Simulink
environment.

### EDK

[EDK](http://www.xilinx.com/ise/embedded/edk_pstudio.htm) (Embedded
Development Kit) compiles the generated HDL code into a bitstream that
runs on the targeted FPGA.

## Design Flow

1.  Create a Simulink model.
2.  Compile with [BEE XPS](BEE_XPS "wikilink").
3.  Program your board.
4.  Test, and repeat.