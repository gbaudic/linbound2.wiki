# How to install

## How to get linbound

As of today, no releases have been produced, so the code is on the repository. Simply clone the git repository. 

The code is being developed with eclipse CDT under Linux, VS 2019 Community on Windows and with Linux as primary target, but is meant to be as cross-platform as possible. In order to compile it, simply use the cmake-based compilation chain. cmake ; make; make install (although you may have surprises when installing, please report them or even better, suggest a fix).  
The cmake script has some variables that you can set before compilation. 

## How to compile

Please refer to the page [[Libraries|Libraries]] for a list of required dependencies. As usual, you will require the development packets (suffixed devel or dev depending on your distribution). The case of [guisan](https://github.com/kallisti5/guisan) is a little bit more special though. The eclipse project file assumes that the static library and the header files have been installed (copied) at a place where g++ can find them without specifying extra options. The configure script uses pkg-config to check for the library presence, so make sure that in addition to the static libary and the header files, the `guisan.pc` file can also be found by pkg-config. 

## How to translate

TBD