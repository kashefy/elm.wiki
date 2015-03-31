We generally follow [Google's C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.html).


Some details specific to our coding style:

# elm namespace

Keep types, structures and routines unique to elm within the elm namespace

`namespace elm {
// unique type, structure or routine
 }`


# Include guards

Start withleading underscore to hint it is internal if it shows up in an IDE's autocomplete.
\_ELM_\<module name>\_\<class\>\_H\_

Repeat as comment in closing #endif

## Example for header file elm/core/signal.h :

`#ifndef _ELM_CORE_SIGNAL_H_`

`#define _ELM_CORE_SIGNAL_H_`

`/* class declaration */`

`#endif // _ELM_CORE_SIGNAL_H_`

# Documentation and Comments

Please help keeping the documentation complete.
Make sure to document
* functions
* classes
* class methods
* class variables

This project follows Doxygen style documentation.

Whenever applicable (algorithm implmentation), please add a citation to the relevant publication using Doxygen's @cite and enter the reference to the relevant docs/*.bib file

Write readable code that requires the least amount of comments by using descriptive variable names. Not doing too many things at once, then add comments wherever necessary.

For inline comments, please use // comments, even if your comment spans across multiple lines.
/* ... */ comments sometimes get in the way when commenting out blocks during debugging.

