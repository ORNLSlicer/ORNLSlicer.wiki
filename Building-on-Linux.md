Linux support is currently in a development stage - as it is used mostly for developers. Production builds of Linux may not be supported as well as they are on Windows, but if you find bugs you should still report them.

# Getting dependencies
A good chunk of the dependencies are contained within our `contrib` folder. However until we finalize our build system, some are unfortunately external. There are two options for getting external dependencies: using [Nix](https://nixos.org/) or using your distribution's own package manager.

## Option 1: Nix
Nix is a build system / package manager that allows developers to specify the exact manor that a package should be built. Currently we only use Nix for its package manager qualities (a proper flake or default.nix coming soon-ish).

You can get Nix by following the quick install instructions [here](https://nixos.org/download.html). The gist of it is that you want to run the following command as a normal user on a system where you have root access:
```bash
$ curl -L https://nixos.org/nix/install | sh
```
This will walk you through the install. Be aware that it adds entries to the current users `$PATH` variable in `.bash_profile`, so make adjustments as necessary for your setup.

Once you have Nix, just navigate to the Slicer 2 directory and run `nix-shell`. This will download all the requirements and dump you in a shell with all the correct dependencies available. You must be in this shell to build and run. If adjustments need to be made, check out the `shell.nix` file in the project directory and make whatever changes you require. You can now skip to [the building section](#Building).

## Option 2: Native 
Nix is convenient when it works but can be a massive pain when it doesn't. For the situations where this is the case, here are the dependencies that you can install using your native package manager.
```
======================
| Package  | Version |
======================
| CMake    | >=3.17  |
| Ninja    | Any     |
| Boost    | 1.72    |
| CGAL     | 5.x     |
| GMP      | Any     |
| MPFR     | Any     |
| Qt5 Base | >=5.9   |
======================
```

# Building
Once the dependencies are squared away, you can do the typical CMake dance to get a working build:
```bash
# From the Slicer 2 dir
$ mkdir build
$ cd build
$ cmake ../
$ ninja
# Building...
# Run it!
$ ./ornl_slicer_2
```

That's really it! If there is some confusion or something described here is incorrect, feel free to reach out to cadkin on Github.