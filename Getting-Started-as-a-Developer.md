This guide will help you get started with the ORNL Slicer 2 codebase. It's assumed you already know how to write C++ and know that Git is a version control system.

## VCPKG Export

We provide our dependencies as a set of pre-built binaries for MSVC 2022 (v14.3x).

1. Download a git client - any will work as long as they support LFS.
    - [Sourcetree](https://www.sourcetreeapp.com)
    - [Github Desktop](https://desktop.github.com)
    - [Git on Windows](https://git-scm.com/download/win)

2. Download [Build Tools for Visual Studio 2022](https://aka.ms/vs/17/release/vs_BuildTools.exe).
    - You may also download the full [Visual Studio Suite](https://visualstudio.microsoft.com/downloads/) if you 
      would like to use that as your IDE.
    - The only required package is `Desktop Development with C++`.
    - Also grab the [Windows 10 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) to get the
      CDB debugger. You only need the debugger from this package.
    
3. Download [CMake](https://cmake.org/download/) and [Ninja](https://github.com/ninja-build/ninja/releases).
    - For CMake, use the installer executable. When installing make sure you check `Add to System Path`.
    - For Ninja, it is a standalone executable. You will have to add it to your PATH manually.
        1. Copy Ninja somewhere that makes sense. For instance `C:/devel/tools/ninja/` or `C:/Program Files/Ninja/`.
        2. Go to control panel and open `Edit environment variables for your account`.
        3. Click on `PATH` and then the Edit button.
        4. In the new box that pops up, click new and enter the path that you copied Ninja to.

4. Download [Qt Creator](https://github.com/qt-creator/qt-creator/releases).
    - You should grab the qtcreator-Windows-MSVC-xxxxxxxx.7z release as well as qtcreatorcdbext-windows-x64-msvc-xxxxxxxx.7z. These contain a portable executable of QtCreator and support for the CDB debugger.
    - Move both of these files to `C:/Program Files/QtCreator` and extract both to this location.
    - The Qt Creator executable is contained within the bin directory. You should pin the application to your taskbar for easy access.

5. Download the repo sources: https://github.com/ORNLSlicer/Slicer-2
    - Ensure that you download with LFS.
    - If you are using the CLI version of git, the following commands will download the repo:
      ```
      > git lfs install
      > git clone git@github.com:ORNLSlicer/Slicer-2.git
      ```
      Note this assumes that you have SSH keys setup for your GitHub account.

6. Download the dependencies zip: https://github.com/mdfbaam/prebuilt/raw/master/slicer2/build/msvc143_deps.7z
    - Extract this 7z file to the `contrib` folder.
    - Rename the extracted `vcpkg-export-xxxxxxxxx` folder to simply `vcpkg`.
    - If you wish to create your own dependencies, VCPKG instructions can be found [here](https://github.com/ORNLSlicer/Slicer-2/wiki/vcpkg).

7. Configure QtCreator to use MSVC.
    - Go to `Edit > Preferences`.
    - Under `Kits > Kits`, check if a kit was automatically found.
    - If not, add a new kit. 
        1. Name the kit `MSVC 143`.
        2. Under C/C++ compiler, choose `Microsoft Visual C++ compiler 17.3.xxxxx.xxx (amd64)`
        3. Under debugger, choose `Auto detected CDB at C:\...`
        4. Under CMake tool, choose `System CMake at C:\...`
        5. For CMake generator, click change. In the box that pops up choose `Ninja` as your generator and `<none>`
           for the extra generator.
    - Mark this kit as default.
           
8. Open the CMakeLists.txt in QtCreator.
    - Configure your build types / build directories (the defaults are fine) and click continue.
    - You should be now be able to compile the project.

# Other Topics

## Python 3

We use Python to auto-generate the master settings JSON file from a spreadsheet. If you want this to be run 
automatically you must install python.

1. Download [Python3](https://www.python.org/downloads/) and install.
    - You should download the newest installer.
    - While installing, make sure you enable PIP and elect to have Python added to your path. You can choose
      either system path (all users have access) or user path (only you will have access).
      
2. Open a Powershell and use pip to install dependencies.
    - Navigate to `$REPO_ROOT/lib/libslicer2/scripts/ods/` with `cd`.
    - Run the following to required dependencies:
      ```
      > pip install -r requirements.txt
      ```
      
3. Rerun the CMake.
    - Make sure you restart your IDE first.
    - In QtCreator, use `Build > Clear CMake Configuration` and then `Build > Run CMake`.
    - The `master.json` will now be automatically generated if mss.ods changes.

## CUDA

CUDA is used to provide GPU acceleration for various algorithms. We optionally support this so as long as you aren't
working on GPU algorithms you probably don't need this. If you are however, use the following steps to get everything
setup.

1. Download the [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) and install.
    - Since we use C++ 20, you must use CUDA 12.0 or greater.
    - All the default options should be fine during install.

2. After installation, rerun the top level CMake.
    - Make sure you restart your IDE first.
    - In QtCreator, use `Build > Clear CMake Configuration` and then `Build > Run CMake`.
    
For more information, see the wiki page on [CUDA]().
    
## Doxygen

Doxygen is used to automatically generate documentation pages from source code. This is optional. Besides being helpful
externally, it is also helpful internally as a quick reference to any part of the code-base.

1. Download and install both [Doxygen](https://www.doxygen.nl/download.html) and [Graphviz](https://graphviz.org/download/).

2. After installation, rerun the top level CMake.
    - Make sure you restart your IDE first.
    - In QtCreator, use `Build > Clear CMake Configuration` and then `Build > Run CMake`.
    - Doxygen information will be generated every time the CMake is run.
    - If you would like to generate docs every time the project is built, set `slicer2view_DOC_CONTINUOUS` to ON
      in the CMake. If you do so, please note that you should build `slicer2view` on a fast storage device to
      cut down on doc build time.

For more information, see the wiki page on [Doxygen]().

# General Workflow
Our general workflow is the standard workflow as outlined by Github.  A summary can be found here: https://guides.github.com/introduction/flow/.  

Before you begin making contributions to Slicer 2, you must have an issue from our issue tracker assigned to you.   Issues are not limited to bugs, but also include new features.  You will make code changes in your own branch, after pulling from the `master` branch.  You should keep your branch up to date with `master` as you work. Once your changes are ready, submit a pull-request to merge your changes into `master`.  Your pull-request **must** reference the appropriate issue in the issue tracker.  Your pull-request will then be reviewed by an admin and either approved for merge or rejected with comments on what needs to be changed. 

As you're developing, you may discover bugs that should be added to the tracker.  Please review our wiki page on the proper form for submitting issues here: [[Submitting Issues|Submitting Issues]].  Any issue that does not conform to the standard will be removed.  The tracker can be found here: https://github.com/ORNLSlicer/Slicer-2/issues

Additionally, please also review the coding standards for Slicer 2 ([[Coding Standards|Coding Standards]] ). These guidelines will be applied to any code submissions.  Code not meeting these guidelines will be rejected for revision. In general, we are not hypervigilant about all the listed standards. One big one is the number of columns in a line. You're welcome to exceed it within reason. What we don't want is having to scroll horizontally for days to read the end of the line. Any existing code can be viewed for an example of what contributions should look like.
