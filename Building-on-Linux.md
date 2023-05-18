Linux support is currently in a development stage as it is used mostly for developers. Production builds of Linux may not be supported as well as they are on Windows, but if you find bugs you should still report them.

# Getting dependencies
There are two options for getting external dependencies: using [Nix](https://nixos.org/) or using your distribution's own package manager.

## Option 1: Nix
Nix is a build system / package manager that provides means to deterministically build and distribute software. It provides a number of useful facilities for both developers and package consumers alike.

There are a couple of different ways you can get Nix - either via the [official installer](https://nixos.org/download.html) or the [Determinate Systems installer](https://github.com/DeterminateSystems/nix-installer). We recommend the Determinate Systems installer as it automatically enables the usage of Nix flakes which is our preferred method of interacting with Nix. If you install via the official installer, be sure to enable flakes. See [here](https://nixos.wiki/wiki/Flakes) for more details.

Once you have Nix, just navigate to the Slicer 2 directory and run `nix develop`. This will download all the requirements and dump you in a shell with all the correct dependencies available. You must be in this shell to build and run. If adjustments need to be made, check out the `flake.nix` file in the project directory and make whatever changes you require.

You can now skip to [the building section](#Building).

## Option 2: Native 
If you cannot install Nix for whatever reason, you may also use your native package manager. The required packages are as follows:

```
GCC/G++
git
git-lfs
cmake
ninja
assimp
cgal
eigen3
gmp
mpfr
nlohmann_json
qt5-base
qt5-charts
qt5-base-private (if not bundled with qt5-base)
```

On `Ubuntu 22.04` you can install these packages with the following command:
```
sudo apt install cmake g++ git git-lfs libassimp-dev libcgal-dev libeigen3-dev libgmp-dev libmpfr-dev libqt5charts5-dev ninja-build nlohmann-json3-dev qtbase5-private-dev qtbase5-dev
```

# Building
Once the dependencies are squared away, you can do the typical CMake dance to get a working build:
```bash
# From the Slicer 2 dir
$ mkdir build
$ cd build

# Build with Ninja
$ cmake .. -GNinja 
$ ninja
# Building...

# Run it!
$ ./ornl_slicer_2
```