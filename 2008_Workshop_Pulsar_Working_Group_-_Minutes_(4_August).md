## Open discussion (abridged)

Matthew Bailes: Using the ATNF [DFB
board](http://www.atnf.csiro.au/research/pulsar/ppta/index.php?n=Hardware.DFB)
for the [APSR pulsar
machine](http://astronomy.swin.edu.au/pulsar/?topic=apsr). Software on
there (dspsr+[psrdada](http://psrdada.sourceforge.net/)) can fold up to
20 pulsars in about twice realtime. We're memory bandwidth-limited
there, perhaps folding on GPUs may be better for multi-psr folding.
(Also see [powerpoint presentation
here](http://www.lorentzcenter.nl/lc/web/2008/306/presentations/Bailes.ppt).)

Paul Demorest: For building a completely new machine, psrdada might be
interesting. For upgrading (G)ASP the
[arts](http://www.astro.ubc.ca/people/stairs/asp.html) code works so
we'll stick with that. It now includes GPU code which is implemented for
[BON](http://snns.in2p3.fr/ressources/Confcontrib/meetings/0804meeting_Theureau.pdf)
upgrade. You can check out the UDP network code used for GUPPi, on these
[bzr](http://bazaar-vcs.org/) links:

  - <http://www.cv.nrao.edu/~pdemores/bzr/net_test/>
  - <http://www.cv.nrao.edu/~pdemores/bzr/guppi_daq/>

This code writes guppi data to
[psrfits](http://www.atnf.csiro.au/research/pulsar/psrfits/index.html)
format on disk.

Ismael Cognard: On those GPUs we do 1Mpt FFTs. For the next-gen GPUs we
expect to do 100MHz BW per next-gen GPU
([GT280](http://www.hothardware.com/articles/NVIDIA_GeForce_GTX_280_and_GTX_260_Unleashed/)),
with more bandwidth and twice the CPU of the current generation. The
folding is done outside the GPU, in the CPU.

Glenn Jones: Do XAUI cards exist for PCs (so not 10GE)? John Ford:
Myricom has cards that strip off 1st level already, in firmware.. but
would difficult to rework.

Peter McMahon: There's now a full stokes version of
[Parspec](Parspec "wikilink"), will release that too. M.Sc. thesis
covering the development of the [ATA "Fly's Eye" Pulse
Finder](ATA_"Fly's_Eye"_Pulse_Finder "wikilink"),
[BAPP](BAPP "wikilink"), [Parspec](Parspec "wikilink"), the [Nancay
CoDeDi Pulsar Machine](Nancay_CoDeDi_Pulsar_Machine "wikilink"), and
related spinoffs of these projects is available for
[download](http://casper.berkeley.edu/McMahon-Thesis.pdf).