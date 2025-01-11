D-Rats is a communication platform inspired by the Icom D-Star radios.

Nothing currently in D-Rats actually requires an Icom D-Star radio.
D-Rats can be used over any type of radio that offers a serial port for transmitting data.

D-rats can operating over a number of Ham Radio transports including AX.25 and can interface with various Internet services.

This is a the start of a rewrite of the D-Rats program.

The goals of this rewrite are:

* Cross platform and standards compliant
* Native Microsoft Windows support since most users are running Microsoft Users.
* Remove dependency on GTK+, allow alternate GUI APIs.
* Improve documentation and testing of the d-rats internals

There appear to be 3 alternatives to GTK+ for Windows users.  Tkinter, WxPython, or Kivy.

The WxPython and Kivy appear to require modules to be installed from PyPI.   Kivy appears to have less support but may allow building android and IOS packages.

I want to structure as much of d-rats as possible to be independent of the GUI package that is used.

The new structure will be multiple PIP installed python packages that will be compatible with PyPI and I plan to try to get the py2exe to build a Windows executable.

Community support is very welcome.  In order to update the these WIKI pages, you just need to request to join the ham-radio-software project with your github account.

The child article for this wiki will need to have a numeric prefix so that they are listed in the desired order.  Multiple articles of equal importance
can share the same numeric prefix.

If needed we can renumber the prefixes or make other changes if it makes things easier for the readers.

00000 - 00099 Are for assisting with installation and use of D-Rats2
00100 - 00199 Are for documenting information on the structure of the projects
00200 - 00299 Are for documenting development setups

