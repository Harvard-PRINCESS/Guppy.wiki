# Hamlet Tutorial

## What is Hamlet
## How to write a Hamlet file and understand what it means

Compiling Hamlet (on it's own):

```
ghc -i..//tools/hamlet/. -odir  ./tools/tools/hamlet/. -hidir  ./tools/tools/hamlet/. -rtsopts=all --make  ..//tools/hamlet/Main.lhs -o  ./tools/bin/hamlet $(LDFLAGS) -i..//tools/fof 
```

Running it:

```
./tools/bin/hamlet ..//capabilities/caps.hl ./x86_64/include/barrelfish_kpi/capbits.h ./x86_64/capabilities/cap_predicates.c ./x86_64/capabilities/user_cap_predicates.c 
```

## Glossary
## Code to read

### In the source

- [capabilities/caps.hl](https://github.com/Harvard-PRINCESS/barrelfish/blob/master/capabilities/caps.hl) - capabilities definition file
- [include/barrelfish_kpi/capabilities.h](https://github.com/Harvard-PRINCESS/barrelfish/blob/master/include/barrelfish_kpi/capabilities.h) - required capabilities definitions
- [tools/hamlet/Main.lhs](https://github.com/Harvard-PRINCESS/barrelfish/blob/master/tools/hamlet/Main.lhs) - Hamlet executable entry point
- [tools/hamlet/Parser.lhs](https://github.com/Harvard-PRINCESS/barrelfish/blob/master/tools/hamlet/Parser.lhs) - Hamlet syntax specification
- [tools/hamlet/HamletAst.lhs](https://github.com/Harvard-PRINCESS/barrelfish/blob/master/tools/hamlet/HamletAst.lhs) - Hamlet AST...
- [tools/hamlet/HamletBackend.lhs](https://github.com/Harvard-PRINCESS/barrelfish/blob/master/tools/hamlet - /HamletBackend.lhs) - Hamlet Backend...

### In the build tree

- build/x86_64/capabilities/*.c - Hamlet output C


