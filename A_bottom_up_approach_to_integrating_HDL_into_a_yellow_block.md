This page is an alternative guide to "yellow blocking" a new interface
to be used by the CASPER toolflow. It represents a different approach to
that described in [How to make a "yellow"
block](How_to_make_a_"yellow"_block "wikilink") (essentially a
reordering of steps), but since the toolflow can be fairly impenetrable
to a new developer, both guides are worth reading.

## Foundations

Before you even think about making a new yellow block, you need a pretty
good grounding in how the toolflow works, and what it is doing at
various stages.

First thing's first -- read the [Toolflow
Introduction](Toolflow_Introduction "wikilink") by Henry Chen.

The highlights of this document are:

  - A CASPER compile starts with a minimalist EDK project (the so called
    "base package"), containing all the infrastructure needed for the
    foundations of a complete piece of firmware.
  - A complete design is constructed by adding peripheral cores (pcores)
    to this base package.
  - System generator turns your simulink model into one big block of
    HDL, with inputs and outputs where Xilinx Gateway blocks are used.
    This HDL blob can then be added to the base project as a pcore.
  - Yellow blocks are also associated with such pcores.
  - Matlab controls the show by working out which yellow block pcores
    need to be put in your EDK project, and making various modifications
    to the base project.
  - Once a complete EDK project has been generated, the Xilinx compiler
    does its thing and, all things going to plan, returns a bit file.

That make sense?

No? Go back and read the [Toolflow
Introduction](Toolflow_Introduction "wikilink") again, and then we'll
investigate a bit more.

## Poking around EDK

### system.mhs

Fire up Simulink, create a new model -- give it a name ending in
_simulink (you'll see why in a bit) -- throw down a few software
registers (some for inputs, and some for outputs, connected together)
and the usual MSSGE and System Generator blocks and run a compile. After
a few minutes, everything should be completed.

When the compile's done, head into the compile directory at
<my_model_path>/XPS_<hardware_platform>_base

Open up system.mhs with a text editor and have a perusal.

This is the top level description of your design. It is, in many ways
similar to a top level verilog or VHDL file, just with its own syntax.
In it you'll see some top level port definitions, which map to FPGA
pins, various instances of infrastructure stuff (clock managers, an epb
interface to the PowerPC, etc) as well as instances for each of the
software registers you put in your design. Note also that there is an
instance with the same name as your simulink model. This is the
instantiation of the pcore containing the Simulink stuff compiled by
System Generator.

You're about to create a new pcore for your new yellow block - since the
system generator pcore has the same name as your model file, and if
you're like me you saved your simulink model with a name reflecting the
new yellow block you're about to make, adding _simulink to your model
name will help you being confused by too many things with the same name.

Now is probably a good time to read the [EDK Platform Specification
Format reference
manual](http://www.xilinx.com/support/documentation/sw_manuals/xilinx13_2/psf_rm.pdf),
or at least the first couple of chapters which describe .mhs syntax

### pcores

Having diligently read the EDK manual, have a look at the pcores
instantiated in system.mhs. Each pcore has its own directory inside
<my_model_path>/XPS_<hardware_platform>_base/pcores. Have a look
inside one of these pcore directories - it should contain a "data"
directory, inside which is a .mpd (Microprocessor Peripheral Definition)
file describing the peripheral modules ports, and a directory containing
either HDL code describing the module, or netlist descriptions. Have a
poke around thesem and then unfortunately it's time for a bit more
reading -- chapters 3 and 4 of the [EDK reference
manual](http://www.xilinx.com/support/documentation/sw_manuals/xilinx13_1/psf_rm.pdflink)
explain how to write a .mpd wrapper for your HDL code.

### User constraints

As well as the collection of peripherals, the top level ports of your
EDK project need to be connected to pins on the FPGA you're compiling
for. The user constraint file at
<my_model_path>/XPS_<hardware_platform>_base/data/system.ucf describes
these connections (and various other constraints). You should see that
all the top level ports of system.mhs are mapped to pins in this file.
Hopefully it's reasonably self explanatory how the system.ucf syntax
works (at least for simple things like pin assignments), but check out
the [Xilinx .ucf
documentation](http://www.xilinx.com/support/documentation/sw_manuals/xilinx13_1/cgd.pdf)
if you want or need more.

### core_info.tab

Not actually part of the EDK part of the toolflow, but worth knowing
about before you start trying to add your own pcores, is
<my_model_path>/XPS_<hardware_platform>_base/core_info.tab. This is a
text file mapping shared memory addresses to register/bram names.
Remember those registers in your Simulink model which ended up as
peripherals in system.mhs? Go back to system.mhs and find their
instantiations. Each should have a parameter giving it a memory address.
The addresses used should match the addresses appearing in
core_info.tab (see the maillist thread
[1](http://www.mail-archive.com/casper@lists.berkeley.edu/msg01546.html)
here to get an explanation of what the numbers in the file mean).

The core_info.tab file is only used at the last stage of the toolflow,
when the .bit file is turned into a .bof. The boffile uses the
information core_info.tab to allow the power pc to refer to registers
by name.

## Adding your own pcore

Some folks like to start the yellow blocking process in simulink and
matlab. I think a much less painful approach is to start by directly
modifying the EDK project. To do this I'm going to assume that you have
some working HDL ready for insertion into the project.

### Step 1: Making a pcore

Remember, you have all the pcore files in
<my_model_path>/XPS_<hardware_platform>_base/pcores to use for
reference. Make a new directory
<my_model_path>/XPS_<hardware_platform>_base/pcores/<my_pcore_name>_VERSION
and add the following (you may not need all of these). Assuming you're
creating a brand new pcore, VERSION should probably be "v1_00_a",
though other suffixes can be used if you want multiple versions of the
pcore to co-exist in harmony.

hdl/

  -
    verilog/
      -
        Put your verilog source files here
    vhdl/
      -
        Put your VHDL source files here

coregen/

  -
    If your code requires coregen products, keep the \*.xco, \*.cgp
    coregen files here. These files aren't required \[I think\], but
    serve as a good place to archive your coregen project should you
    need to check what the core is or regenerate its netlist.

netlist/

  -
    This is where black boxed files go. The only required files are
    \*.xco, \*.veo, \*.ngc

data/

  -
    <my_pcore_name>_v2_1_0.bbd
      -
        This is the "Black Box Definition" file. Here you need to make a
        comma separated list of any required .ngc filenames used in your
        code.
    <my_pcore_name>_v2_1_0.pao
      -
        This is the "Peripheral Analysis Order" file. Here you list all
        the HDL modules used in your code. Start with the deepest nested
        module first.
    <my_pcore_name>_v2_1_0.mpd
      -
        This is the "Microprocessor Peripheral Description". Here you
        specify the top level ports, and some module parameters. See the
        [EDK reference
        manual](http://www.xilinx.com/support/documentation/sw_manuals/xilinx13_1/psf_rm.pdflink)
        for more information.

Once you've constructed the above set of files, you should have a pcore
ready to instantiate in your EDK project. At this point, do yourself a
favour and copy your new pcore somewhere safe. You're currently working
in your models compile directory, and if you hit the wrong button you
can easily overwrite your hard work with stuff from a "clean" toolflow.

### Step 2: Instantiating your pcore

Now you have a (working?) pcore, you can instantiate it at the top level
of your design, by editing
<my_model_path>/XPS_<hardware_platform>_base/system.mhs

  -
    **Pro tip**: Instantiations in system.mhs are analysed in the order
    they appear in the file. If you add your module towards the top of
    this file it means that you won't need to wait for all the boring
    bits of the project to be checked before finding out if your module
    has any errors.

The syntax of system.mhs should be fairly straightforward (there's
already a lot of code in there to use as examples), but check out the
first few chapters of the [EDK reference
manual](http://www.xilinx.com/support/documentation/sw_manuals/xilinx13_1/psf_rm.pdflink)
for syntax tips.

Again, system.mhs is liable to be overwritten should you execute a
complete compile of your simulink model. If you think this is likely,
make sure your changes are backed up somewhere safe.

### Creating external connections

Pin assignments (and other user constraints) are set in
<my_model_path>/XPS_<hardware_platform>_base/data/system.ucf

Add your own assignments and constraints here (if you need any).

As with system.mhs, sensible backup rules apply here.

## Compile your Project

Once you've modified your project as above, you're ready to compile. You
can do this from the normal bee_xps GUI.

  -
    **NB:** Only check the option 'EDK/ISE/Bitgen'. You want EDK to
    compile the project as it currently exists in
    <my_model_path>/XPS_<hardware_platform>_base/, not as it currently
    exists in simulink (which, remember, doesn't have any reference to
    the yellow block you are making).

At this point, you'll no doubt find some problems with your code. With
any luck the error messages thrown are useful and you can identify and
fix any problems.

TO BE CONTINUED