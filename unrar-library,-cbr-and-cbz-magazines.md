cbz magazines should just work. They are zipped collections of jpeg images. Lazylibrarian looks for page 000, or page -00, or cover.jpg   This should cover most cases. If there is another common format that I haven't included, please let me know.

cbr is a little more difficult. These are rar archives, so we need an unrar library. You may already have one on your system (usually called unrar.dll or libunrar.so). Lazylibrarian does not include an unrar library as it is architecture dependant.

You can download UnRAR library sources (and/or binaries) from:
http://www.rarlab.com/rar_add.htm
and compile (you may need to rename the makefile that you want to use according to your OS) and install it from there: Note that for lazylibrarian we need the library sources, https://www.rarlab.com/rar/unrarsrc-5.6.4.tar.gz or a later version, not the binary.  
$ make lib  
$ sudo make install-lib  
$ sudo ldconfig

For Windows you can also download the already compiled library (http://www.rarlab.com/rar/UnRARDLL.exe).
