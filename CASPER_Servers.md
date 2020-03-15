For details about the lab subnet, see the [CASPER
Subnet](CASPER_Subnet "wikilink") page. To set up a new server visit the
[CASPER Server Configuration](CASPER_Server_Configuration "wikilink")
page.

## Linux Servers

### logrus

  - **OS**: RHEL5
  - **model**: [Sun Ultra
    24](media:SunUltra24ProductGuide.pdf "wikilink")
      - **CPUs**: 2x Dual Core Intel Core2 Duo
      - **RAM**: 4GB DDR2 667MHz (4x 1GB)
      - **disks**: 250GB (2x 250GB SATA II disks w/ software raid1)
  - **IPs**:
      - eth0: 128.32.62.208 (logrus.eecs.berkeley.edu)
      - eth1: dynamic
      - eth2: dynamic (10GbE)
  - **services**:
      - Terry's thesis.

### oly

  - **OS**: RHEL5
  - **model**: [Sun SunFire
    X2200](media:SunSunFireX2200ProductGuide.pdf "wikilink")
      - **CPUs**: 2x Quad Core AMD Opteron
      - **RAM**: 16GB DDR2 667MHz (8x 2GB)
      - **disks**: 250GB (2x 250GB SATA II disks w/ software raid1)
  - **IPs**:
      - eth0: 128.32.62.220 (oly.eecs.berkeley.edu)
      - eth1: 192.168.1.200 (oly-caspernet)
  - **services**:
      - 11.4 toolflow

### otto

  - **OS**: Debian 5.0 (Lenny)
  - **model**: [Sun SunFire
    X2200](media:SunSunFireX2200ProductGuide.pdf "wikilink")
      - **CPUs**: 2x Quad Core AMD Opteron
      - **RAM**: 16GB DDR2 667MHz (8x 2GB)
      - **disks**: 250GB (2x 250GB SATA II disks w/ software raid1)
  - **IPs**:
      - eth0: 128.32.62.235 (otto.eecs.berkeley.edu)
      - eth1: 192.168.1.201 (otto-caspernet)
  - **services**:
      - 11.3 toolflow

### zuul

  - **OS**: Debian 5.0 (Lenny)
  - **model**: [IBM xSeries
    345](media:IBMx345ProductGuide.pdf "wikilink")
      - **CPUs**: 2x Dual Core Intel Xeon
      - **RAM**: 4GB DDR 533MHz (4x 1GB)
      - **disks**: 72GB (6x 12GB Ultra320 SCSI disks w/ hardware raid5)
  - **IPs**:
      - eth0: 128.32.62.211 (zuul.eecs.berkeley.edu)
      - eth1: 192.168.1.101 (zuul-caspernet)
  - **services**:
      - dhcp - for the CASPER subnet.
      - nfs - serving `/` for ROACH boards.

## Windows Servers

### roachnest

  - **OS**: Windows 2003 Server
  - **model**:
  - **IPs**:
      - eth0: 128.32.62.233 (roachnest.eecs.berkeley.edu)
  - **services**:
      - 10.1 toolflow

### staypuft

  - **OS**: Windows 2003 Server
  - **model**:
  - **IPs**:
      - eth0: 128.32.62.241 (staypuft.eecs.berkeley.edu)
  - **services**:
      - 10.1 toolflow

## Non-lab Servers

### cancer

  - **OS**: Fedora 7 (Moonshine)
  - **model**: The Terminator
      - **CPUs**: 2x Dual Core Intel Pentium M
      - **RAM**: 6GB
      - **disks**:
          - 120GB (1x 120GB SATA II disk)
          - 500GB (2x 500GB SATA II disks)
          - 500GB (1x 500GB SATA II disk)
  - **IPs**:
      - eth0: 128.32.92.235 (cancer.berkeley.edu)
  - **services**:
      - flyseye stuff

### casper

  - **OS**: Debian 5.0 (Lenny)
  - **model**: fell off the back of a truck
      - **CPUs**: 1x Dual Core Intel Core2 6420
      - **RAM**: 2GB
      - **disks**: 80GB (2x 80GB 5400rpm laptop disks w/ software raid1)
  - **IPs**:
      - eth0: 128.32.18.176 (casper.berkeley.edu)
  - **services**:
      - www
      - svn

### paper1

  - **OS**: Ubuntu 8.10 (Intrepid Ibex)
  - **model**: custom ASA Computers box (1U)
      - **CPUs**: 2x Quad Core Intel Xeon
      - **RAM**: 16GB
      - **disks**: 250GB (1x 250GB SATA II disk)
  - **IPs**:
      - eth0: 128.32.62.213 (paper1.eecs.berkeley.edu)
  - **services**:
      - paper stuff

### pattern

  - **OS**: Debian 5.0 (Lenny)
  - **model**: [Sun Ultra
    24](media:SunUltra24ProductGuide.pdf "wikilink")
      - **CPUs**: 2x Dual Core Intel Core2 Duo
      - **RAM**: 4GB DDR2 667MHz (4x 1GB)
      - **disks**: 250GB (2x 250GB SATA II disks w/ software raid1)
  - **IPs**:
      - eth0: 192.65.176.148
  - **services**:
      - serendip 5 data recorder

[{{PAGENAME}}](Category:Inventory "wikilink")