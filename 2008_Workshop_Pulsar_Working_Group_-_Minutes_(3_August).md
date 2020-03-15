## Present

Glenn Jones, Walid Majid, Laura Spitler, Griffin Foster, Ismael Cognard,
John Ford, Mitchell Mickaliger, Tom Kuiper, Bernd Klein, Fatih Aybar,
Andrew Siemion and Oren Milgrome.

## Synchronization between FPGAs

John Ford: Work on GUPPi is wrapping up. The majority of time has been
spent tracking down weird problems about synchronization between BEE2
FPGAs, and between BEE2s and IBOBs.

Glenn Jones: Wrote blocks for abstracting synchronized communication
between FPGAs over XAUI connections. Memo forthcoming.

Oren Milgrome: A diagnostic technique that is implemented in the ATA
beamformer is a counter that keeps track of the number of clock cycles
between 1PPS signals. This helps for making corrections when a clock is
skipped, for example.