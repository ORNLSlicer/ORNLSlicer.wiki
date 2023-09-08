[VCPKG](https://github.com/microsoft/vcpkg) is a tool created by Microsoft that acts as a source-based OS-agnostic package manager. It is a quite flexible tool that allows for easy integration into CMake based projects. We use it in Slicer 2 for building and distributing our build-time dependencies on Windows.

We have our own [internal fork](https://github.com/mdfbaam/vcpkg) of VCPKG that we use to pin the current versions of the packages and make ad-hoc tweaks. If you need to add or modify packages in the VCPKG export bundle, please use this repo instead of the upstream Microsoft repo.

## Getting VCPKG

You only need to get the actual VCPKG utility if you need to modify the build dependencies. It is not required to build Slicer 2 or any of its components.

1. Download and install your compiler of choice.
    - Some compilers behave better with VCPKG than others. For instance, MinGW64 has issues compiling OpenVDB.
    - For recipes that are "guaranteed" to build, use MSVC 2022.

2. Download VCPKG from our internal fork: https://github.com/mdfbaam/vcpkg
    - By forking, we have pinned our dependencies to their current versions. If you would like to use a newer
      package definitions, see [Updating Dependencies](#updating-dependencies).
    - Due to the path length limitation in Windows, you should download your VCPKG install to a near top-level
      path - something like `C:/vcpkg/` or `C:/devel/vcpkg/`. Not doing so may cause some builds to fail.
    - Alternatively, you can also use `--x-buildtrees-root=C:\.vcbuild` when building use a shorter path when building.
      
3. Bootstrap VCPKG.
    - Open a Powershell and navigate to the directory where you installed VCPKG.
    - Run the following to bootstrap VCPKG:
      ```
      > bootstrap-vcpkg.bat
      ```
    - This will install `vcpkg.exe` into the current directory.
    
4. Add to `PATH`. (OPTIONAL)
    - If you want to be able to use VCPKG from any directory, you can add it to your account path variable.
        1. Go to control panel and open `Edit environment variables for your account`.
        2. Click on `PATH` and then the Edit button.
        3. In the new box that pops up, click new and enter the path that you bootstrapped VCPKG in.

## Getting Base Dependencies

If you just installed VCPKG you will need to get the base dependencies for Slicer 2 before you can make any changes.

1. Open a Powershell instance and run the following command to install all required dependencies:
   ```
   > vcpkg --triplet x64-windows install assimp libarchive boost cgal openvdb nlohmann-json eigen3 qt5 qt5-charts
   ```
    - This will take a very long time to build.
    - If you are running this behind a firewall (e.g. ORNL's firewall), some packages may fail to download completely.
      In this case, you should download the failed sources manually to the $VCPKG_ROOT/downloads folder. The packages 
      with known download failures are:
      ```
      https://mirrors.ocf.berkeley.edu/qt/official_releases/jom/jom_1_1_3.zip - copy and rename the copy to jom_1_1_3-5b158ead.zip, both copies are needed.
      https://www.python.org/ftp/python/3.10.7/python-3.10.7-embed-amd64.zip
      ```
    - When downloading externally, the hash of the file might change due to firewall restrictions. If this occurs, try
      downloading directly via CURL:
      ```
      > curl -O [url]
      ```
      If you still have issues, you might need to download on another computer external to the firewall-ed network.

## Adding New Dependencies

1. [Download all base dependencies](#getting-base-dependencies). 
2. Find the package you wish to install.
    - You can find available packages by running:
      ```
      > vcpkg search [your_query]
      ```
3. Install the new dependency.
    - Use the following command:
    ```
    > vcpkg --triplet x64-windows install [your_new_dependency]
    ```
    - The same advice applies as when downloading the base packages - ensure that your download hashes match and your
      build path is short enough.

## Updating Dependencies

Since we have an internal fork of VCPKG, you must update the fork to update the dependencies. 

1. Sync the fork with upstream.
    - There are a number of ways to do this for different clients.
    - GitHub provides good instructions for Git CLI [here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork#syncing-a-fork-branch-from-the-command-line).
    - You should NOT sync with the WebUI. Test the merge locally first then push the sync to our internal fork:
      ```
      > git remote add upstream git@github.com:microsoft/vcpkg.git
      > git pull upstream master
      [ do your upgrade and test ]
      > git push origin master
      ```
    
2. Bootstrap VCPKG.
    - Open a Powershell and navigate to the directory where you installed VCPKG.
    - Run the following to bootstrap VCPKG:
      ```
      > bootstrap-vcpkg.bat
      ```
    - This will update the installed VCPKG executable in the installation.

3. Update packages.
    - To get a list of upgradable packages use:
      ```
      > vcpkg update 
      ```
    - To run the update use:
      ```
      > vcpkg upgrade
      ```
    - For more information look at the [Microsoft docs](https://learn.microsoft.com/en-us/vcpkg/commands/update).

4. Test the updates.
    - See [testing](#testing) for an easy method of testing the updates.

5. Export a new dependency bundle.
    - See [the next section](#exporting-a-new-dependency-bundle).

6. Push the updates back to the internal repo.

## Exporting a New Dependency Bundle
    
1. Export a new zip file with the built dependencies:
    - Run:
      ```
      > vcpkg --triplet x64-windows export --7zip assimp libarchive boost cgal openvdb nlohmann-json eigen3 qt5 qt5-charts [any_additional_dependencies]
      ```
    - This will generate a 7zip file titled `vcpkg-export-20xxxxxx-xxxxxx.7z`.
2. Upload the new dependency bundle to the [prebuilt](https://github.com/mdfbaam/prebuilt) repository via LFS.
    - If this is replacing the old dependency bundle make sure you let the team know.
    
## Testing
If you just wish to test the dependency instead of packaging it, you can also temporarily set `CMAKE_TOOLCHAIN_FILE` in `scripts/vcpkg/vcpkg.cmake` to the vcpkg.cmake from your local installation of VCPKG. This toolchain file will be located in `$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake`.

This will allow you to test the dependency before packaging it. Remember to change your toolchain file back when you properly export your dependencies bundle.
