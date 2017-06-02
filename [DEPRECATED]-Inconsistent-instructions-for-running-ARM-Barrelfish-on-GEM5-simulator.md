ALTERNATIVES TO GEM5: ARM DS-5 A9 FVP (fixed virtual platform). qemu versatile express dev board emulation (VEMM...). 

FEEDBACK FROM MOTHY: "we like arm FVPs"

[http://wiki.barrelfish.org/Running_on_gem5](http://wiki.barrelfish.org/Running_on_gem5) says to make this edit to <builddir>/hake/Config.hs:

    armv7_platform = "gem5" (change from armv7_platform = "pandaboard")

But Config.hs contains no such line.

Of more concern is that when you search for gem5 in the source repo itself,
/tools/arm_gem5/README starts off with the line “XXX - this is outdated”

ACTION ITEM: Mark will follow up on arm emulators via the barrelfish mailing list as needed.

WHY IS THIS IMPORTANT: It would be good to find out whether errors running user programs are general to ARM barrelfish, or specific to running on Panda vs. Gem5
