This guide will help you get started with the ORNL Slicer 2 codebase. It's assumed you already know how to write C++ and know that Git is a version control system.

We recommend that you use a Windows machine for development because it is what most of our developers are using. There is limited support for Linux.

# Getting the Tools
You will need a few things before you begin development on the project. You should install the tools in this order:

### 1. A Git client. Some examples are:
   - [Sourcetree](https://www.sourcetreeapp.com/)
   - [Github Desktop](https://desktop.github.com/)
   - Gitkraken
   - CLI options (if you already know how to use git):
      - Git Bash for Windows
      - `git` on Linux

### 2. Git LFS. 
   >This may be bundled with your git client. You can skip this step if you chose Sourcetree or Github Desktop.
   
   - We use this to store binary files, such as images, models, & data
   -  Download here: https://git-lfs.github.com/
   > **Do not** clone the repo without first installing LFS! Otherwise, you will need to re-clone it.

### 3. A C++ Compiler
   - Windows: Install [Visual Studio 2019](https://visualstudio.microsoft.com/vs/older-downloads/) with the following package(s):
	   -  Desktop development with C++ 
   -  Linux: you should already know how this works.
  
 ### 4. Qt
   - Open Source Qt: https://www.qt.io/download-open-source
   - You will have to make a free account to download & install
   - Select "Custom Installation"
      - Under **Qt 5.15.2**, select these packages:
         - MSVC 2019 (64-bit)
         - Sources (As of July 2022 - don't install; [Qt bug](https://bugreports.qt.io/browse/QTBUG-104862) prevents download of this package and including it in install will abort the installation)
         - Qt Charts
         - Qt Data Visualization  (optional, but occasionally useful for debug)
         - Qt Debug Information Files
      - Under developer and designer tools, select:
         - Qt Creator Debugger Support 
         - Debugging Tools for Windows
         - Cmake
         - Ninja
### 5. Python
   - This project uses a python script to automatically generate the settings configuration file
   - Download here: https://www.python.org/downloads/
   - Select 'add to PATH' option during install. Accept all other default options
### 6. Perl
   - This project uses an additional module  with dependencies on perl to build
   - Perl for Windows: https://strawberryperl.com/

### 7. (Optional)  An IDE
   - Qt comes bundles with Qt Creator; this is what most of our developers use
   - You can use any IDE you're comfortable with, such as CLion or VS2019.
  	
### 8. Cmake 
   > CMake comes bundled with new versions of Qt, so a separate install is no longer necessary
   - Be sure to install in system path
   - Download here:  https://cmake.org/download/

### 9. (Optional) Automatic Doxygen Generation
   - See the [Generating Documentation with Doxygen](https://github.com/mdfbaam/ORNL-Slicer-2/wiki/Generating-Documentation-with-Doxygen) page for more info on how to setup Automatic Doxygen Builds

### 10. (Optional) GPU Acceleration using NVIDIA CUDA
   - [CUDA installation instructions](https://github.com/mdfbaam/ORNL-Slicer-2/wiki/GPU-Acceleration-in-Slicer-2)


> If you are using a machine at the MDF or a Unix system, you may already have some of these tools installed.


# Setting up the Project
1. Clone the [Slicer 2 Repo](https://github.com/ORNLSlicer2/Slicer-2.git) using your git client. Be sure to recursively clone submodules.
2. Make a new branch and give it a name that uniquely identifies it as yours. Typically, we name branches with our first names.
3. Open a command prompt. Then, navigate to `your_slicer_directory\scripts`. Run the following command: `py -m pip install -r .\requirements.txt`
4. Once you have checked out your new branch, open the `CMakeLists.txt` file in the root of the Slicer 2 project.
5. Click Build > Run CMake
6. Build and run project.
   - In Qt Creator, you can select between 3 "Run" profiles:
      - Debug: Includes all the debug info, might take a long time to build
      - Release: No debug info, will build faster
      - Release with Debug Info: includes limited debug information, builds faster than true Debug but slower than Release  
   - The first build will take a significant amount of time regardless of which profile is used.

# General Workflow
Our general workflow is the standard workflow as outlined by Github.  A summary can be found here: https://guides.github.com/introduction/flow/.  

Before you begin making contributions to Slicer 2, you must have an issue from our issue tracker assigned to you.   Issues are not limited to bugs, but also include new features.  You will make code changes in your own branch, after pulling from the `master` branch.  You should keep your branch up to date with `master` as you work. Once your changes are ready, submit a pull-request to merge your changes into `master`.  Your pull-request **must** reference the appropriate issue in the issue tracker.  Your pull-request will then be reviewed by an admin and either approved for merge or rejected with comments on what needs to be changed. 

As you're developing, you may discover bugs that should be added to the tracker.  Please review our wiki page on the proper form for submitting issues here: [[Submitting Issues|Submitting Issues]].  Any issue that does not conform to the standard will be removed.  The tracker can be found here: https://github.com/ORNLSlicer/Slicer-2/issues

Additionally, please also review the coding standards for Slicer 2 ([[Coding Standards|Coding Standards]] ). These guidelines will be applied to any code submissions.  Code not meeting these guidelines will be rejected for revision. In general, we are not hypervigilant about all the listed standards. One big one is the number of columns in a line. You're welcome to exceed it within reason. What we don't want is having to scroll horizontally for days to read the end of the line. Any existing code can be viewed for an example of what contributions should look like.
