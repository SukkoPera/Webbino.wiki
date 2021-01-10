In order to put HTML webpages and other files inside your sketch using the `FlashStorage`, you will need to convert it to a *C Header File* (`.h` extension). Webbino provides a program to do so. You can either download it [from this link](https://github.com/SukkoPera/Webbino/blob/master/tools/html2h.py) or find it into the `tools` subdirectory of the library, as installed in the Arduino `libraries` folder.

## Prerequisites ##
The program is actually a script written in the [Python programming language](https://www.python.org/), thus you have to install it first if you do not have it already. In order to check, open a terminal window and enter `python -V`. If it is installed and available in the *PATH*, you should get something like this:

```
sukko@shockwave ~ $ python -V
Python 3.9.1
```

Under Linux and macOS you will probably find that it is already installed, while on Windows this is less likely. You can get a good version at [ActiveState](https://www.activestate.com), but others might do.

The script should work with any 3.x version of Python.

## Preparing the Content Folder ##
The script will convert all the files it finds under a directory of your choice, recursing into subdirectories, hence you need to put all the content you want to make available in a single directory, with the same exact directory structure you expect to have on the webserver.

The process is also easier if you copy the `html2h.py` alongside your content directory (NOTE: *alongside*, not *within*).

## Doing the actual conversion ##
- Open a terminal window
`cd` to the directory containing your content directory and run:

```
sukko@shockwave SimpleServer $ python html2h.py webroot > html.h 
Processing directory: .
Processing text file: ./index.html
Processing binary file: ./logo.gif
Total files processed: 2

Put the following in your sketch:

#include "html.h"

const Page page01 PROGMEM = {index_html_name, index_html, index_html_len};
const Page page02 PROGMEM = {logo_gif_name, logo_gif, logo_gif_len};

const Page* const pages[] PROGMEM = {
	&page01,
	&page02,
	NULL
};
```

In this example *webroot* is the name of the content directory. The script will produce an `html.h` file that will need to be copied alongside your sketch file (`.ino`) and show some code on your terminal. That code will need to be copied **verbatim** into your sketch.

**NOTE:** Whenever you make a modification to your content files, you will need to run the script again and update the `html.h` file in your script: