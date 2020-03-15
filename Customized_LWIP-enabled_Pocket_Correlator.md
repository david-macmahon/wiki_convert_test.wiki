## News and Updates

Nov 26, 2007: Uncovered a small bug in the sync_gen block that caused
delayed application of updated sync_period. Fix currently compiling.
Nov 25, 2007: Compiled design at 205MHz, working great at 200MHz.
June, 2008: 13.5 MHz band, 1024 channels design deployed at Green Bank
on PAPER array to track satellites.

## Diagrams and Images

  - View [top level block
    diagram](http://casper.berkeley.edu/projects/pocketcorr-lwip/pocoforwiki.pdf)

## Pocket Correlator Software

Most recent software development for PoCo is in the CASPER SVN
repository at
<http://casper.berkeley.edu/svn/trunk/projects/pocketcorrelator/poco-0.1.0/>

  - [udprec.c: Raw UDP Packet
    Recorder](udprec.c:_Raw_UDP_Packet_Recorder "wikilink")
  - [corrplot.c: Real-Time Plotting Correlator Data w/
    GRACE](corrplot.c:_Real-Time_Plotting_Correlator_Data_w_GRACE "wikilink")
  - [configure.c: Generate Configuration
    Scripts](configure.c:_Generate_Configuration_Scripts "wikilink")
  - [poco_conf.py: Configure an IBOB over Ethernet w/
    Python](poco_conf.py:_Configure_an_IBOB_over_Ethernet_w_Python "wikilink")

## Useful Software Tools

A great tool for real time plotting and visualization is
[GRACE](http://plasma-gate.weizmann.ac.il/Grace/).
See: [GRACE/CASPER Real-time plotting
HOW-TO](GRACE_CASPER_Real-time_plotting_HOW-TO "wikilink")
[Netcat](http://netcat.sourceforge.net/download.php) is very useful for
writing/sending configuration scripts.
[Note on editing Netcat source for microsecond delay
intervals](Note_on_editing_Netcat_source_for_microsecond_delay_intervals "wikilink")
[Example of using netcat with configuration
scripts](Example_of_using_netcat_with_configuration_scripts "wikilink")
[Ethereal/Wireshark](http://www.wireshark.org/)

## Deployments

[UNC PARI Pocket Correlator](UNC_PARI_Pocket_Correlator "wikilink")

[PAPER SatCorr](PAPER_SatCorr "wikilink")