![Doxygen Logo](https://www.doxygen.nl/images/doxygen.png)
## Background
Doxygen is a documentation generating and analysis tool that is used in the Slicer 2 project. It is capable of automatically parsing our source code into a HTML-based website that displays classes, comments, and diagrams outlining the structure of the project. For more information on Doxygen see [their documentation](https://www.doxygen.nl/manual/index.html).
> **Note:** Automatic Doxygen generation is optional, however _the usage of Doxygen directives when documenting is required by our coding standards_

## Automatic Doxygen Generation Setup
All that is needed to setup automatic Doxygen builds is the instillation of a couple of tools. These instructions are written at a high enough level to work for any system or architecture.
1. Install Doxygen from [the official repository](https://www.doxygen.nl/download.html)
   - For Windows you can install from the binaries
   - For Debian systems you can use `sudo apt-get install doxygen`
2. Install GraphViz from [the official repository](https://graphviz.org/download/)
   - For Windows you can use the installer
   - For Debian systems you can use `sudo apt install graphviz`
3. Restart your computer
4. Re-run the CMAKE for the Slicer 2 project

## Accessing Generated Doxygen Documentation
The generated Doxygen static website can be be accessed by opening the index.html file in `<slicer 2 build dir>/doc/html/index.html`. It is recommended you make a shortcut to open this HTML website in your browser for easier access. Everytime Slicer 2 is built, this website will be regenerated for you, however your HTML shortcut will continue to work.

## Documenting with Doxygen
For specific rules on what Doxygen comments we require in the Slicer 2 project please see the [Comment Style](https://github.com/mdfbaam/ORNL-Slicer-2/wiki/Comment-Style) page.
In addition, [this cheatsheet](https://www.mitk.org/images/1/1c/BugSquashingSeminars$2013-07-17-DoxyReference.pdf) provides an excellent overview of the many commands Doxygen supports.