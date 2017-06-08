## June 7: Alex, Crystal, Mark, and Ming

- Question from Mark: paging init code for x86_64 is complicated. This week my goal was to keep investigating it. should I keep looking at x86_64, which is super complicated, or should I just team up with Crystal on ARM at this point, especially since you mentioned the whole my_arm thing. And dive right into identifying good areas for synthesis in ARM. Answer: put x86_64 on backlog and work with crystal on ARM

- Read [Open for discussion] document and the stuff that it links to, including David's list of MD code in various kernels

- next, look at locore and syscalls. Look at them in os161 and find parallels in barrelfish. Follow a syscall in barrelfish

- read the oft-rejected [private] ETH VM paper (second half). More accurate than capability docs but may still not directly align with the code. Questions about unpublished paper go in private Docs wiki.

- Alex and I should prep some capability related questions and talk with someone at ETH sooner rather than later: this friday or potentially next week. We mean not to put pressure on the thesis writer, but to ask some questions in a casual way.  Read VM paper before talking to him.

- Ming's questions on Open for Discussion material [Crystal ARM, Mark x86_64]
1) does bfish have any machine dep sys calls that turn on and off depending on which arch 
2) why doesn't ARM turn off interrupts during boot? These answers should be children of issue #33

- put a ticket on the back log: organize the Guppy wiki with a table of contents, aka organize the side bar. uses slashes in github wiki page names and it will organize them on the menu a certain way

- Question: who is Gerald Fry.
Answer: Software engineer at CRA (edited)

- Going away party PL group. Tonight (june 7) at 6:30pm at midwest grille in Cambridge [DONE]

- ming's task this week is hamlet stuff secondary to Alex

- Alex will write a python script for visualizing capability retyping tree  [DONE]

- We should have 10 or 15 minutes back-and-forth standups. Ming wants Wednesdays. Crystal, Mark, and Alex want every day. Ming says okay to trying every day. 12:30pm.

- In the wiki you can link to issues by typing #issuenumber or Guppy#issuenumber? For other repos try documents#issuenumber.

- get second pandaboard running today