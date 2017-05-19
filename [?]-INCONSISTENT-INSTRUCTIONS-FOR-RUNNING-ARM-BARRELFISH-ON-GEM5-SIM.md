[http://wiki.barrelfish.org/Running_on_gem5](http://wiki.barrelfish.org/Running_on_gem5) says to make this edit to <builddir>/hake/Config.hs:

      armv7_platform = "gem5" (change from armv7_platform = "pandaboard")

But Config.hs contains no such line.

Of more concern is that when you search for gem5 in the source repo itself,
/tools/arm_gem5/README starts off with the line “XXX - this is outdated”

ACTION ITEM: Mark requested subscription to the barrelfish mailing list, and will follow up about this.

WHY IS THIS IMPORTANT: It would be good to find out whether errors running user programs are general to ARM barrelfish, or specific to running on Panda vs. Gem5
