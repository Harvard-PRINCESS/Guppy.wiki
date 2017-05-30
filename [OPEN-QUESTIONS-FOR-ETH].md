This is where we keep questions for the Barrelfish team at ETH Zurich

Skype meeting Friday, June 2 at 11:00am EST.

- machine dependence of VFS implementation -- what other normally machine independent layers are incompletely implemented?

- documentation for hamlet?

- working documentation for VM design? existing pdf doc clearly predated implementation by quite a bit

- architecture agnostic set of regression tests from usr/tests?

- code composer/RDF translation tool from targetDB XML to mackerel?

- is there a significant reason that flounder/mackerel aren't implemented in FoF? (or did they just significantly predate FoF)

- which of the tests in /usr/tests (and enumerated in hake/menu.lst.arch are currently expected to be working for {x86_64 (qemu), armv7 (panda)}

- do any of the ARM/KEIL FVP scripts actually work? if not, what is the primary arm emulator? (qemu vemm board emu, gem5 -- which we have had issues with, ??)

- quick summary of what is arch specific about lua interpreter? (is it the loader?)