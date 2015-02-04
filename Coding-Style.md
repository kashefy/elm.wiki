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