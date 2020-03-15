**Corr** is a Python library for interacting with CASPER packetized
correlators. It can also be used as a general-purpose control framework
for ROACH-based CASPER instruments.

## Dependencies

You need Python 2.5 or later.

  - In Debian, you should be all set.
  - In RHEL5, you need to install a newer version, as described
    [here](CASPER_Server_Configuration#Python "wikilink").

You'll also need easy_install to get packages from PyPI.

  - In Debian, `apt-get install python-setuptools`.
  - In RHEL5, `yum install python26-distribute` from epel.

Some libraries also need access to Python headers.

  - In Debian, `apt-get install python-dev`.
  - In RHEL5, `yum install python26-devel` from epel.

For basic Corr functionality (ie, just board control), you need the
following libraries:

  - [Karoo Array Telescope Communication Protocol
    library](http://pypi.python.org/pypi/katcp) on PyPI.
  - [NumPy](http://pypi.python.org/pypi/numpy) - array processing for
    numbers, strings, records, and objects
  - [Correlator Control package](http://pypi.python.org/pypi/corr) on
    PyPI containing ROACH KATCP wrappers.

For full Corr functionality, you'll need the following additional
libraries:

  - [AIPy](http://pypi.python.org/pypi/aipy) - Astronomical
    Interferometry in Python
  - [PyEphem](http://pypi.python.org/pypi/pyephem) - Scientific-grade
    astronomy routines

## Installation

For almost all of the dependencies, you can just download/unpack the
library and run:

``` bash
$ python setup.py install
```

Under RHEL5, you'll want to use *python2.6* instead *python*.

### NumPy

In Debian: Install the latest version of
[NumPy](http://packages.debian.org/stable/python-numpy) from the Debian
repository.

``` bash
$ apt-get install python-numpy
```

In RHEL5: You can `easy_install-2.6 numpy`, but you will not get the
latest version. This is a problem if you plan to use other python
packages (eg, matplotlib). We strongly recommend that you download the
source from [NumPy](http://sourceforge.net/projects/numpy/files/) and
install it with `setup.py` as described above.

## Usage

### Basic ROACH board interaction

To interact with a board, just instantiate an FpgaClient object.

``` python
from corr import katcp_wrapper
myroach = katcp_wrapper.FpgaClient('HOSTNAME', 7147)
```

You can interact with the board by calling FpgaClient methods on
`myroach`. Since iPython supports tab-completion, you can type
`myroach.` and hit **Tab** twice to get a list of available methods.

To see what .bof files are available on a given ROACH:

``` python
myroach.listbof()
```

To run one of the listed .bof files, you can program the FPGA:

``` python
myroach.progdev('BOF_FILENAME')
```

Once something is running on the FPGA, you can see what registers are
available:

``` python
myroach.listdev()
```

To write to two registers called `control` and `my_other_register` and
then read out a signed integer called `status_signed` and an unsigned
integer called `status_unsigned`:

``` python
myroach.write_int('control',23)
myroach.write_int('my_other_register',0x56)
x = myroach.read_int('status_signed')
y = myroach.read_uint('status_unsigned')
```

To read out a BRAM called `data` and filled with 1024 32-bit unsigned
big-endian (ROACH's PPC is big-endian) values:

``` python
import struct
x = myroach.read('data', 4096)
y = struct.unpack('>1024I', x)
```

That should be enough to get started. For information about any
unfamiliar tab-completed command, use the built-in python help system:

``` python
help roach.read_dram
```

### ADC controls

The ADC interfaces are still pretty crude and have not been thoroughly
tested (in some cases not yet tested at all). YMMV. The iADC and KATADCs
have slightly different interfaces. In both cases, registers on the ADCs
are write only so you can't confirm that your commands have been
successfully applied by reading them back.

**[iADC](ADC2x1000-8 "wikilink") example** Consider the case where we'd
like to switch the ADC in Zdok slot 0 into interleaved mode, sampling
input "I" with an 800MHz sampling clock and rerun the built-in
self-calibration. Then we'd like to adjust the built-in analogue gain to
+1dB on one input and -1dB on the other.

``` python
corr.iadc.set_mode(myroach,mode='SPI')
corr.iadc.configure(myroach,0,mode='inter_I',cal='new')
corr.iadc.analogue_gain_adj(myroach, 0, gain_I=1, gain_Q=-1)
```

**[KATADC](KatADC "wikilink") example** In addition to the
IIC-controlled analogue frontend, the KATADC includes an onboard EEPROM
which stores serial number, chip ID, front-end ID and calibration data.
AFAIK, these are shipped blank from Digicom. There are also onboard
temperature sensors (ambient and on-die) which can be queried using this
library.

``` python
corr.katadc.set_interleaved(myroach,0, 'I')
corr.katadc.get_ambient_temp(myroach,0)
corr.katadc.eeprom_details_get(myroach,0)
```