# Motivation:

We want to support names like sys#time and sys#net#tcp.

# Challenge:

How to specify a module is nested like that (sys#time)? How to specify it is not nested (linked_list, not container#linked_list)?

# Proposal:

Module names are always the full path. This is true today in how the llvm backend generates names, so that "a/foo" doesn't collide with "b/foo". What changes is how an import is named.

Today, imports are named by the last path element.

Let's add an extension:
  • if the path contains //, then the import is everything to the right of the right-most // with / changed to #.
  • otherwise, if the path contains a /, the import name is everything to the right of the right-most /.
  • otherwise the import name is the full path.
Import names must not contain non-identifier characters other than # as replaced for /.

# Alternative:

Could just change the parser to allow # in mod tag names. Then module directories can be named with #:

    modules/basic
    modules/container/linked_list
    modules/sys
    modules/sys#time
    modules/sys#net#tcp

but, this makes for ugly directory names. Some tools may treat # as an illegal path character, or may interpret in some annoying way.

Further, why have the module to make this extra requirement on what the user calls it. For example, some packages may want to call "http/server" just "server", but others "http#server".