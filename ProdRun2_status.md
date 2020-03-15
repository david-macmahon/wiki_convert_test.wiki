## ROACH Production Run 2 Test Record

|                |                  |                                 |                       |                                |                   |                      |                 |                  |               |                      |                                    |
| -------------- | ---------------- | ------------------------------- | --------------------- | ------------------------------ | ----------------- | -------------------- | --------------- | ---------------- | ------------- | -------------------- | ---------------------------------- |
| **Serial no.** | **Date of Test** | **Pass/ Fail? Upon first test** | **Nature of Failure** | **Work done fixing the board** | **CPLD Revision** | **Monitor Revision** | **uBoot Build** | **Final Status** | **Burn in ?** | **Date of shipping** | **Shipping Destination / Remarks** |
| 020201         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020202         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020203         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020204         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020205         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020206         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020207         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020208         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020209         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020210         | 2009/08/04       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020211         | 2009/08/05       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020212         | 2009/08/06       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020213         | 2009/08/06       | Fail                            | DHCP did not start    |                                |                   |                      |                 |                  |               |                      |                                    |
| 020214         | 2009/08/06       | Fail                            | DHCP did not start    |                                |                   |                      |                 |                  |               |                      |                                    |
| 020215         | 2009/08/07       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020216         | 2009/08/07       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020217         | 2009/08/07       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020218         | 2009/08/07       | Fail                            | USB Error             |                                |                   |                      |                 |                  |               |                      |                                    |
| 020219         | 2009/08/07       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020220         | 2009/08/07       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020221         | 2009/08/07       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
| 020222         | 2009/08/07       | Pass                            | N/A                   | N/A                            | 7.5.6             | 7.3.0                | 2008.10-svn2157 | Pass             | Yes           |                      |                                    |
|  |

[Back](ROACH "wikilink")

# Yields

# What is tested?

  - JTAG interfaces: Actel, PPC, FPGA, CPLD
  - Voltage rails: 12v, 5v, 3v3, 2v5, 1v8, 1v5, 1v, 1v5aux
  - Device temperatures
  - Basic Xport operation
  - Basic Actel operation
  - Basic PPC operation
  - Basic PPC-DRAM interface
  - PPC-I2C interfaces
  - I2C EEPROM
  - RS232 serial port
  - 1GbE network port
  - USB port
  - Onboard FLASH
  - FPGA-CPU interface
  - FPGA-DIMM interface
  - FPGA to all CX4 ports
  - FPGA-QDR interface
  - QDR memories

# NOT tested

  - GPIO ports
  - Zdok Ports
  - SMA clock connectors
  - QDR JTAG
  - MMC/SD card slot

# Burn-in test

  - Not run for Production Run 2