# Introduction
Since version 4.2, some Archi functions can be invoked from the Command Line Interface. This can be useful for automating tasks. It means that Archi runs without launching a GUI.

## Basic format
The basic format of the CLI is as follows.

Windows

`Archi -application com.archimatetool.commandline.app -consoleLog -nosplash [options...]`

Linux

`./Archi -application com.archimatetool.commandline.app -consoleLog -nosplash [options...]`

Mac

`Archi.app/Contents/MacOS/Archi -application com.archimatetool.commandline.app -consoleLog -nosplash [options...]`

## Use

This can be invoked from a terminal interface or as part of a script (bash, batch, etc). The parts of this line are:

`Archi` - the name of the binary

`-application com.archimatetool.commandline.app` - this ensures that the CLI and not the main application is launched

`-consoleLog` - ensures that a log is visible to display messages and exceptions

`-nosplash` - Don't show a splash screen when launching

[options...] - various options for different tasks.
