(courtesy @ericlu)

look at all the tools in the tools directory it will all be written in filet o
fish because filet o fish actually explicitly EXECUTES the language, the
semantics are explicit there is an automagic translation to C once you've
specified stuff for their semantics constructs

if there's anything not written against filet o fish then highlight it and
figure out what it is---it'd probably be because it's tiny filet o fish is
haskell btw

understanding semantics: read the fof doc, which is the code---which will be
obvious. this maps to this tiny C construct, that maps to that...  build simple
small step semantics model, you should be able to

more politically, ming dunno how to define a machine in david's machine language
that works the only thing that works is the sys161 language, and trivial
perturbations killed


bintools: two of us in one day (don't spend more than a day on bintools) code
transforms into some representation, then into another then ad hoc printf c
code..... wew lad

target gen directory build rep rep.ml and .mli exports the actual AST he
intended to parse, so focus on that

from there he compiles out into the text...

the meanings of the things in the mips file will be there very operational: "do
complex thing" invoked many times w/ different flags even the sys161 description

want: basic doc on what he intended, what's there, what isn't one needs to be
able to define... armv5 at least a real mips riscv as well as an AVR and ant if
it can't do that then reassess its use at all or fix it at the moment it's a
bunch of layers away from the actual intended language which is just that
datastructure

maybe an hour out of that, write some small file that should still parse---like
a two bit instruction line, halt go, whatever if it can't parse and generate,
then it must be reported to margo... and not to anyone else machine description
language from dave problems -> margo talking to dave will take more time it
would seem care more about what's there than what he intends to fix and then
margo deals with the rest



unless she says to abandon barrelfish, we should all end up being able to write
enough to write programs that work in bfish---or at least be able to take
copious notes about it

eventually we will define a language, and all will contribute to the spec, and
all will help improve it but to have anything to say, with regards to improving
it, we need to use it, and then to know how it is deficient alex will be able to
play with logic, and particularly as we start to look at code synthesizers for
the problem we're solving, we will have to get fancy: relying on Z3 will not be
enough. likely we'll have to go into lean and find some small possibly
non-convex domain specific logics and we won't be able to jam it into Z3 unless
everyone loves coq, we're gonna do lean, since ming can get a change made within
a day


assessment who is most competent in which languages will alex be able to write
arbitrary languages we will output C and if must ASM then will IR then pump it
down or maybe bytecode if enough bytecode support

the worry is: LLVM is C11, and we can all hack C11, and so can stackexchange
filet o fish is an unknown quantity: can we hack effective haskell? and hake is
also literally just executing haskell everything that calls itself a DSL here is
just haskell just like figaro is just scala

DSLs: input is this, input has these semantics (hopefully denotational, so that
it's declarative), and these semantics boil down into simple C files that are
human-readable

are the DSLs useful enough that it's worth it to bring everyone through haskell
bootcamp?  or should we just hack everything in C, build our own small framework
in C... or ocaml and have a smaller group hacking on that or we switch to LLVM:
the backup is, if we have to build code synthesis into LLVM, then that will be a
real contribution

but we still must ask whether we even want to build on barrelfish build
something with a very small CPU driver if not, we are NOT building a new kernel,
but maybe a stripped down 4 BSD but good chance we do go with barrelfish and
whatever fxnality in mackerel...


mackerel in libraries in user-level libraries ... a diagram


### HAMLET

from http://www.barrelfish.org/publications/gerber-master-vm.pdf

> "Having defined that ordering, we need to implement a comparison function that actually
uses the ordering. As Barrelfish has a domain specific language (DSL) for its capability
types (Hamlet), implementing the comparison function meant modifying Hamlet’s DSL
compiler. To make the implementing the comparison function easier, we also added
functions that return the address and size of a capability to Hamlet."

the address operator must be dynamic, as physical addresses won't be resolvable until runtime. the size operator should be statically computable, but one can imagine situations where they might not be. i have observed these operators in use in caps.hls. most importantly, these operators are _declarative_ and functional. even if we have to resolve an address at runtime, the corresponding capability field is a const.

it would be nice if cap layout could be specified by hamlet

from http://wiki.barrelfish.org/BarcelonaWorkshop2010?action=AttachFile&do=view&target=porting.pdf

> [kernel] engineer and compiler [engineer] must agree on record layout (and calling convention, as an aside..)