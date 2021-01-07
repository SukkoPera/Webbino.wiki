Certain features of Webbino need to be configured in one of its source files: it is named `webbino_config.h` and you will find it in the `src` subdirectory of the Webbino library directory. Libraries are usually installed in the `libraries` subdirectory of your Arduino sketch directory, by the way.

All the settings there have a comment that explains their purpose.

## Platform selection
The most important setting is the first one you'll find in the file, that is the platform selection. You will have to enable **only one** of the subsequent lines, corresponding to the platform you will be using.

**Note that *Enabling* means *removing the comment mark*, while *disabling* means *adding back the comment mark***