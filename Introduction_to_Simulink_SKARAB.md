<div style="color:#B22222;font-size:115%">

![SAlbcgt9_casper_logo-1.png](SAlbcgt9_casper_logo-1.png
"SAlbcgt9_casper_logo-1.png")

<b> Tutorial 1: Introduction to Simulink </b>

Authors: [Amish Patel](user:amishpatel "wikilink") (Version 1)

Estimated completion time: 2 hours

</div>

-----



<div style="background:#FFFFFF;font-size:115%">

# Introduction

In this tutorial, you will create a simple Simulink design using both
standard Xilinx system generator blockset, as well as library blocks
specific to [SKARAB](SKARAB "wikilink"). At the end of this tutorial,
you will have an fpg file and you will know how to interact with your
running hardware design using
[casperfpga](https://github.com/ska-sa/casperfpga) via a Python
Interface.

# Setup

The lab at the workshop is pre-configured with the CASPER libraries,
MATLAB and Xilinx tools. If you want to try this tutorial in your lab,
please refer the topics : H/W & S/W requirements , SET-UP of Tutorials
at WORKSHOP 2011, Compiling the Design & Programming on ROACH FPGA and
Locations & Files information for the WORKSHOP 2011 wherever applicable
in the link [Complete information of Tutorial Lab &
Setup](LOCATIONSandFILES "wikilink").

# Creating Your Design

In order to open MATLAB with the required Xilinx libraries, [navigate to
the mlib_devel folder under
SKARAB](https://casper.berkeley.edu/wiki/Casper_Caltech_Workshop_2017_Tutorials_Help_Page#Preparing_to_run_the_tutorials)
and execute the following command in your terminal window:

`./startsg startsg.local.caltech2017`

This ensures that you have the Xilinx Blockset and CASPER tools loaded
into your Simulink library.

## Create a New Model

Next, open Simulink (either by typing <i>simulink</i> on the MATLAB
command line, or by clicking the Simulink icon in the MATLAB taskbar).

Create a new model:

![Sim_lib_browser.png](Sim_lib_browser.png "Sim_lib_browser.png")

It is a good time to save this new design. There are some Matlab
limitations you should be aware-of:

**Do not use spaces in your filenames**, or anywhere in the file path as
it will break the toolflow.

**Total path length cannot be more than 64 characters**. This refers to
not only the file path, but also the path to **any block within your
design**. For example, if you save this file to
c:\\projects\\myfile.slx, the longest Matlab-indexed path would be
c:\\projects\\myfile.slx\\counter_led. While this is quite short, but
there can be additional blocks hidden underneath some of your top level
blocks. This is the case with GPIO, for example. This will become
clearer later when we demonstrate the use of SubSystems. For now, try to
keep your names short.

Please save your design in your home directory.under
/projects/<YOUR_INITIALS>_t1.slx.

## Add Xilinx System Generator and XSG core config blocks

Add a System generator block from the Xilinx library by locating the
<i>Xilinx Blockset</i> library's <i>Basic Elements</i> subsection and
dragging a <i>System Generator</i> token onto your new file.

![Sysgen_select.png](Sysgen_select.png "Sysgen_select.png")

Do not configure it directly, but rather add a <i>SKARAB</i> Yellow
block from the <i>CASPER XPS System Blockset</i> library to do this for
you:

![Casper_xps_blockset_default_final.png](Casper_xps_blockset_default_final.png
"Casper_xps_blockset_default_final.png")


![Casper_xps_blockset_hw_plat.png](Casper_xps_blockset_hw_plat.png
"Casper_xps_blockset_hw_plat.png")

All hardware-related blocks are yellow and can be found in the <i>CASPER
XPS library</i>. This library contains all the board-specific components
colloquially called "Yellow Blocks."

DSP related blocks are found in the <i>CASPER DSP</i> library and have
other colours. Tutorial 3 will introduce you to these blocks.

Double click on the SKARAB block that you just added. The <i>Hardware
Platform</i> should already be set to <b>SKARAB:xc7vx690t</b>, so go
ahead and set the <i>User IP Clock Source</i> to <b>sys_clk</b>.
sys_clk is the on-board crystal and runs at 156.25MHz.

The <i>User IP Clock Rate (MHZ)</i> is the rate at which you want your
design to run on the board, which should ideally be greater than the
sys_clk. Set the <i>User IP Clock Rate (MHZ)</i> to a value greater
than 156.25MHz (e.g. 230MHz).

![Block_params_skarab.png](Block_params_skarab.png
"Block_params_skarab.png")

This will go off and configure the System Generator block which you
previously added.

You need to add these two blocks for all CASPER designs.

Before moving on, rename the "SKARAB" block, by double-clicking the
name, and replace spaces (" ") with underscores ("_").

## Flashing LED

To demonstrate the basic use of hardware interfaces, we will make an LED
flash. With the FPGA running at 156.25MHz (or greater), the most
significant bit (msb) of a 27 bit counter will toggle approximately
every 0.86 seconds. We can output this bit to an LED on a SKARAB.
SKARAB's have eight LEDs - four green LEDs and four red LEDs. We will
now connect a counter to the first one (LED 0 on SKA-SA and LED 5 on the
Peralex faceplate).

### Add a counter

Add a counter to your design by navigating to Xilinx Blockset -\> Basic
Elements -\> Counter and dragging it onto your model.

![Counter_select.png](Counter_select.png "Counter_select.png")

Double-click it and set it for free running, 27 bits, unsigned.

![Counter_params.png](Counter_params.png "Counter_params.png")

### Add a slice block to select out the msb

We now need to select the [most significant
bit](http://en.wikipedia.org/wiki/Most_significant_bit) (msb) of the
counter. We do this using a slice block, which Xilinx provides. Xilinx
Blockset -\> Basic Elements -\> Slice.

![Slice_select.png](Slice_select.png "Slice_select.png")

Double-click on the newly added slice block. There are multiple ways to
select which bit(s) you want. In this case, it is simplest to index from
the upper end and select the first bit. If you wanted the [least
significant bit](http://en.wikipedia.org/wiki/Least_significant_bit)
(lsb), you can also index from that position. You can either select the
width and offset, or two bit locations.

Set it for 1 bit wide with offset from top bit at zero.

![Slice_params.png](Slice_params.png "Slice_params.png")

### Add a GPIO block

From: CASPER XPS library -\> gpio.

![Gpio_select.png](Gpio_select.png "Gpio_select.png")

Set it to use ROACH2's LED bank as output. Set the data type to Boolean
and the bitwidth to 1 and the GPIO bit index 0 (the first LED).

![Gpio_params_r2.png](Gpio_params_r2.png "Gpio_params_r2.png")

### Add a terminator

To prevent warnings (from MATLAB & Simulink) about unconnected outputs,
terminate all unused outputs using a *Terminator*:
![Terminator_select.png](Terminator_select.png "Terminator_select.png")

From: Simulink -\> Sinks -\> Terminator

Note that all blocks from the *Simulink* library (usually white), will
not be compiled into hardware. They are present for simulation only and
expect continuous signals, not discreet.

Only Xilinx blocks (they are blue with Xilinx logo) will be compiled to
hardware.

For this reason, you need to use *gateway* blocks whenever connecting a
Simulink-provided block (like a scope or constant) for simulations. Some
of the CASPER blocks (like the GPIO block) do this for you with
*sim_reg* and *sim_out*. We will see later how to use a Simulink
*Scope* - a software oscilloscope - to monitor these lines.

### Connect your design

It is a good idea to rename your blocks to something more sensible, like
counter_led instead of just counter. Do this simply by double-clicking
on the name of the block and editing the text appropriately.

To connect the blocks simply click and drag from the 'output arrow' on
one block and drag it to the 'input arrow' of another block. Connect the
blocks together: Counter -\> Slice -\> gpio as showing in digram below.

![Gpio_circuit_r2.png](Gpio_circuit_r2.png "Gpio_circuit_r2.png")

Remember to save your design often.

### Software control

To demonstrate the use of software registers and control of the FPGA
through the PPC, we will add a controllable counter to the above design.
The counter can be started and stopped from software and also reset. We
will be able to monitor the counter's current value too.

By the end of this section, you will create a system that looks like
this:

![Slice_circuit.png](Slice_circuit.png "Slice_circuit.png")

### Add the software registers

We need two software registers. One to control the counter, and a second
one to read its current value. From the CASPER XPS System Blockset
library, drag two Software Registers onto your design.

![SW_reg_select2.png](SW_reg_select2.png "SW_reg_select2.png")

Set the I/O direction to *From Processor* on the first one (counter
control) to enable dataflow to the FPGA fabric. Set it to *To Processor*
on the second one (counter value) to enable dataflow from the FPGA
fabric. Set both registers to a bitwidth of 32 bits.

![Cnt_ctrl_sw_reg_config_r2.png](Cnt_ctrl_sw_reg_config_r2.png
"cnt_ctrl_sw_reg_config_r2.png")
![Cnt_val_sw_reg_config_r2.png](Cnt_val_sw_reg_config_r2.png
"cnt_val_sw_reg_config_r2.png")

Rename the registers to something sensible, as these names are mapped to
filenames in the PPC for controlling the design. Avoid using spaces,
slashes and other funny characters in these names (spaces automatically
get remapped to underscores anyway, but should be avoided for clarity).
Perhaps *counter_ctrl* and *counter_value*, to represent the control
and output registers respectively.

Also note that the software registers have *sim_reg* and *sim_out*
ports. The input port provides a means of simulating this register's
value (as would be set by the PPC) using the sim_reg line. The output
port provides a means to simulate this register's current FPGA-assigned
value.

For now, set the <i>sim_reg</i> port to constant one using a
Simulink-type constant. Found in *Simulink -\> Sources*. This will
enable the counter during simulations.

![Constant_select.png](Constant_select.png "Constant_select.png")

During simulation, we can monitor the counter's value using a scope
(*Simulink -\> Sinks*):

![Scope_select.png](Scope_select.png "Scope_select.png")

### Add the counter

You can do this either by copying your existing counter block
(copy-paste, or ctrl-click-drag-drop) or by placing a new one from the
library.

Configure it with a reset and enable port as follows:

![Counter.png](Counter.png "Counter.png")

### Add the slice blocks

Now we need some way to control the enable and reset ports of the
counter. We could do this using two separate software registers, but
this is wasteful since each register is 32 bits anyway.

So we'll use a single register and slice out one bit for enabling the
counter, and another bit for resetting it. Either copy your existing
slice block (copy-paste it or hold ctrl while dragging/dropping it) or
add two more from the library.

The enable and reset ports of the counter require boolean values (which
Simulink interprets differently from ordinary 1-bit unsigned numbers).
Configure the slices as follows:

Slice for enable: ![Slice_en.png](Slice_en.png "Slice_en.png")

Slice for reset: ![Slice_rst.png](Slice_rst.png "Slice_rst.png")

### Connect it all up

Now we need to connect all these blocks together. To neaten things up,
consider resizing the slice blocks and hiding their names. Their
function is clear enough from their icon without needing to see their
names.

Do so by right-clicking and unchecking Format → Show Block Name. You
could do this with the counter too, but it's not a good idea with the
software registers, because otherwise you wouldn't know how to address
them when looking at your diagram.

![Hide_block_name_new.png](Hide_block_name_new.png
"hide_block_name_new.png")

## Adder

To demonstrate some simple mathematical operations, we will create an
adder. It will add two numbers on demand and output the result to
another software register. Almost all astronomy DSP is done using
fixed-point (integer) notation, and this adder will be no different.

We will calculate a+b=sum_a_b.

![Add_sub_circuit.png](Add_sub_circuit.png "Add_sub_circuit.png")

### Add the software registers

Add two more input software registers. These will allow us to specify
the two numbers to add. Add another output register for the sum output.

Either copy your existing software register blocks (copy-paste or
holding ctrl while dragging/dropping it) or add three more from the
library. Set the I/O direction to From Processor on the first two and
set it to To Processor on the third one.

### Add the adder block

Locate the adder/subtractor block, Xilinx Blockset -\> Math -\> AddSub
and drag one onto your design. This block can optionally perform
addition or subtraction. Let's leave it set at it's default, for
addition.

![Add_sub_basic.png](Add_sub_basic.png "Add_sub_basic.png")

The output register is 32 bits. If we add two 32 bit numbers, we will
have 33 bits.

There are a number of ways of fixing this:

  - limit the input bitwidth(s) with slice blocks
  - limit the output bitwidth with slice blocks
  - create a 32 bit adder.

Since you have already seen slice blocks demonstrated, let's try to set
the AddSub block to be a 32 bit saturating adder. On the second tab, set
it for user-defined precision, unsigned 32 bits.

Also, under overflow, set it to saturate. Now if we add two very large
numbers, it will simply return 2^32 -1.

![Add_sub_output.png](Add_sub_output.png "Add_sub_output.png")

### Add the scope and simulation inputs

Either copy your existing scope and simulation constants (copy-paste or
ctrl-drag) or place a new one from the library as before. Set the values
of the simulation inputs to anything you like.

### Connect it all together

Like this:

![Add_sub_circuit.png](Add_sub_circuit.png "Add_sub_circuit.png")

# Simulating

The design can be simulated with clock-for-clock accuracy directly from
within Simulink. Set the number of clock cycles that you'd like to
simulate and press the play button in the top toolbar.

![Simulate.png](Simulate.png "Simulate.png")

You can watch the simulation progress in the status bar in the bottom
right. It will complete in the blink of an eye for this small design
with just 10 clock cycles.

You can double-click on the scopes to see what the signals look like on
those lines. For example, the one connected to the counter should look
like this:

![Counter_sim.png](Counter_sim.png "Counter_sim.png")

The one connected to your adder should return a constant, equal to the
sum of the two numbers you entered. You might have to press the
Autoscale button to scale the scope appropriately.

![Adder_sim.png](Adder_sim.png "Adder_sim.png")

Once you have verified that that design functions as you'd like, you're
ready to compile for the FPGA...

# Compiling

Essentially, you have constructed three completely separate little
instruments. You have a flashing LED, a counter which you can
start/stop/reset from software and also an adder. These components are
all clocked off the same 156.25MHz system clock crystal and to your
specified User IP Clock Rate, but they will operate independently.

In order to compile this to an FPGA bitstream, execute the following
command in the MATLAB Command Line window:

`>> jasper`

This will run the complete build process over two stages. The first
involving Xilinx's System Generator, which compiles any Xilinx blocks in
your Simulink design, and the windows below should pop up.

![Jasper_sysgen_SKARAB.png](Jasper_sysgen_SKARAB.png
"Jasper_sysgen_SKARAB.png")

After this, the second stage involves synthesis of your design through
Vivado, and creating the final output fpg file that you will use to
program your FPGA. This file will be situated in the 'outputs' folder in
the working directory of your Simulink model. <strong>Note: Compile time
is approximately 15-20 minutes</strong>.

![Tut1_outputs_dir_files.png](Tut1_outputs_dir_files.png
"Tut1_outputs_dir_files.png")

Should you want to run the two stages separately, you can run the
following command in the MATLAB Command Line:

`>> jasper_frontend`

This will run the first of two build processes and output a few debug
messages to the MATLAB Command Line window along the way. Again, during
the compilation and build process Vivado's <i>system generator</i> will
be run, and the windows shown above will pop up.

After this is completed, the last debug message to be output should be
as
follows:

`Run '/path_to/mlib_devel/jasper_library/exec_flow.py -m /home/user/path_to/skarab/tut_intro/skarab_tut_intro.slx --middleware --backend --software' to finish flow`

To execute this (second of two build processes):

  - Open a new terminal window
  - Navigate to mlib_devel/ folder on your development machine
  - Run the `'exec_flow.py ...'` command preceded by the 'python'
    command (as
below)

`user@this-pc:~/path_to/mlib_devel/$ python exec_flow.py -m /home/user/path_to/skarab/tut_intro/skarab_tut_intro.slx --middleware --backend --software`

Should you receive any errors during this, mainly complaining about
Environment Variables, you can solve that by

  - Navigating to the directory where startsg.local is stored (probably
    mlib_devel/)
  - Executing `source startsg.local` will populate the environment
    variables required
  - Run the `'exec_flow.py ...'` command again to initiate the second
    stage of the build process

# Programming the FPGA

Reconfiguration of the SKARAB's SDRAM is done via the casperfpga python
library. The casperfpga package for python, created by the SA-SKA group,
wraps the Telnet commands in python. and is probably the most commonly
used in the CASPER community. We will focus on programming and
interacting with the FPGA using this method.

### Getting the required packages

These are pre-installed on the server in the workshop and you do not
need to do any further configuration.

### Copy your .fpg file to your Server

As per the previous figure, navigate to the outputs folder and
(secure)copy this across to a test folder on the workshop
server.

`scp path_to/your/model_folder/your_model_name/outputs/your_fpgfile.fpg user@server:/path/to/test/folder/`

### Connecting to the board

SSH into the server that the SKARAB is connected to and navigate to the
folder in which your .fpg file is stored.

Start interactive python by running:

`ipython`

Now import the fpga control library. This will automatically pull-in the
KATCP library and any other required communications libraries.

`import casperfpga`

To connect to the SKARAB we create an instance of the SKARAB board;
let's call it fpga. The wrapper's fpgaclient initiator requires just one
argument: the IP hostname or address of the SKARAB board.

`fpga = casperfpga.CasperFpga('skarab_name or ip_address')`

The first thing we do is configure the FPGA.

`fpga.upload_to_ram_and_program('your_fpgfile.fpg')`

Should the execution of this command return true, you can safely assume
the FPGA is now configured with your design. You should see the LED on
the SKARAB flashing. All the available/configured registers can be
displayed using:

`fpga.listdev()`

The adder and counter can be controlled by [writing
to](https://github.com/ska-sa/casperfpga/wiki/API-Documentation#write_int)
and [reading
from](https://github.com/ska-sa/casperfpga/wiki/API-Documentation#read_int)
registers added in the design using:

`fpga.write_int('a',10)`
`fpga.write_int('b',20)`
`fpga.read_int('sum_a_b')`

`fpga.write_int('counter_ctrl',10')`
`fpga.read_uint('counter_value')`

# Conclusion

This concludes the first SKARAB Tutorial. You have learned how to
construct a simple Simulink design, program a
[SKARAB](SKARAB "wikilink") board and interact with it using
[casperfpga](https://github.com/ska-sa/casperfpga) via Python.

In the next tutorial you will learn how to use the 40GbE network
interfaces on SKARAB boards to communicate to another SKARAB. Again,
this will be implemented through MATLAB and tested via casperfpga in an
ipython session.

</div>