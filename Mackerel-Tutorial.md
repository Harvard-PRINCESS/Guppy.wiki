# Mackerel 

Hardware operating code is low-level: regardless of how spiffy or cool your new programming language may be, working with devices is about doing operations on sequences of bits.

Mackerel is an Interface Definition Language (IDL) for hardware functionality. What it does is generate a C header file with all the functions needed to communicate with any given device.

The [Mackerel User Guide](http://www.barrelfish.org/publications/TN-002-Mackerel.pdf) has everything you need to know about Mackerel - what everything in the language means, how to write it, what it generates, etc. 
- Page 36 of PDF has "if I have this example device what C are you going to write for me"
- Pages 7 - 20 of the PDF specify the language syntax and constructs
- Page 20 of the PDF for a walkthrough on what C code is generated
- Page 35 of the PDF says what all of the Mackerel Haskell code does, by file in tools/mackerel

Mackerel used to work by generating C bitfield structs, now is just uses bit masks/shifts.

Also read:
- [Mackerel language source](https://github.com/BarrelfishOS/barrelfish/tree/master/tools/mackerel)
- [Devil: An IDL for Hardware Programming](https://www.usenix.org/legacy/event/osdi00/full_papers/merillon/merillon.pdf)

# Tutorial

For an example read [devices/cpuid_intel.dev](https://raw.githubusercontent.com/BarrelfishOS/barrelfish/master/devices/cpuid_intel.dev), which specifies what data is returned by the CPUID opcode on IA-32 (32-bit x86).

Every Mackerel files defines what a single device looks like.

```
device <name> [lsbfirst|msbfirst] (args) "description"
{
   declaration;
   ...
};
```

`lsbfirst/msbfirst` says the ordering of the bitfields in this device and `args` specifies how you access a device (by specifying relevant addresses, referred to farther down in the desc). In Barrelfish, `devices` have `registers` than live in a particular `address space` that knows about how the registers are laid out. The declarations inside `device` block can be one of the following:

- `constants` - just C enums, used for things like saying what values a particular register can take on
- `register` - describes a hardware register/register set
    - for each register there are attributes that define whether read-only, read-write, can only be 0 or 1, etc.
- `regtype` - type of register - can specify width of register or what `constants` it can take on
- `space` - describe device-specific address space. These are either RAM, I/O, or PCI. 
- `regarrays` - array of hardware registers
- `datatype` - basically a struct def for a in-memory representation of hardware data structure (e.g. pagetables)

From a device spec Mackerel will generate a C header file with the following:
- a C struct representing the device and its registers
- initialization stub for that C struct
- a C enum with all the device registers
- A printf/pretty-print function for the device

For constants/registers/regarrays/address spaces, Mackerel basically does the same thing - generate a struct and some stubs to interact with that (for example with registers generate read/write stubs), and and init/print function declarations.

# Caveats for synthesis

- "Mackerel files cannot currently say how registers in a particular space are accessed; this functionality must be provided externally by the programmer (typically by short inline functions)"
- On the header files Mackerel generates: "The file includes only one other header file: mackerel.h. This latter header file includes declarations for the low-level read and write functions that Mackerel code requires, and some other
preprocessor macros to ensure correct C code generation." (similar to Hamlet pre-fab code)




