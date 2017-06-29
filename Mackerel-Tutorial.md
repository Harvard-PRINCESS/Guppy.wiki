# Mackerel 

Hardware operating code is low-level: regardless of how spiffy or cool your new programming language may be, working with devices is about doing operations on sequences of bits.

Mackerel is an Interface Definition Language (IDL) for hardware functionality. What it does is generate a C header file with all the functions needed to communicate with any given device.

# What to read

- [Mackerel language source](https://github.com/BarrelfishOS/barrelfish/tree/master/tools/mackerel)
- [Devil: An IDL for Hardware Programming](https://www.usenix.org/legacy/event/osdi00/full_papers/merillon/merillon.pdf)

# Example/Walkthrough

[devices/cpuid_intel.dev](https://raw.githubusercontent.com/BarrelfishOS/barrelfish/master/devices/cpuid_intel.dev) specifies what data is returned by the CPUID opcode on IA-32 (32-bit x86).

Here is what kind of things you specify with the language and whether they are just mappings or is there anything like retyping that is done...

# Synthesis Ideas