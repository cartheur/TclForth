## TclForth

A multi-platform desktop Forth system based on Tcl/Tk.  

### Overview
TclForth uses Tcl as its native language. The Forth code and colon words are compiled to Tcl procedures that pass arguments and results on a stack. The stack items are handled as local variables. The Forth and Tcl procedures coexist in the Tcl namespace and are all taken care of by the Tcl runtime system. Thus, the Tcl bytecode interpreter is also the inner interpreter of TclForth.

### Features

* Universal desktop Forth 
* A TclForth program runs unchanged in Windows, OS-X, Linux, and more
* Native data types array, string, list, and dict
* Native local variables
* Native graphical toolkit based on Tk
* Native database (Metakit)
* TclForth is special. [Explore](https://github.com/wejgaard/tclforth/wiki) a new Forth universe.
