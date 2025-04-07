---
title: Getting Started
---

Setting up the development environment on **Windows** is streamlined using **WSL2** (Windows Subsystem for Linux), which allows us to use a cross-compiler for native Windows executables. This simplifies support and enables greater automation. While these instructions are tailored for **Windows with WSL2**, much of the setup also applies to **Linux** and **macOS**—simply omit the WSL-specific steps and use your native shell environment instead.  
> **Note:** At this time, we only support **Visual Studio Code (VSCode)** as the development environment.


## 1. Enable Windows Long-Path Support
By default, Windows limits file paths to 260 characters, which can cause issues with deep directory structures used in development. Enabling long path support allows the system to handle longer paths. **For more information, see** [Microsoft's official long path support guide](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=powershell).
- **Open** a **Powershell** as an `Administrator` and run the following command:
  ```
  New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
  ```
- **Restart** your computer to apply the changes.


## 2. Install WSL2
Windows Subsystem for Linux (**WSL**) allows you to run a Linux environment directly on Windows without the overhead of a traditional virtual machine. **For detailed guidance, see** [Microsoft's official WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install).
- **If** using an ORNL computer, see [Installing WSL2 on an ORNL Windows Computer](https://code.ornl.gov/groups/mdf/-/wikis/Installing-WSL2-on-an-ORNL-Windows-Computer). 
- **Otherwise**, proceed with the following:
  - **Open** a **Powershell** window.
  - **Install WSL2** with `Ubuntu 22.04`:
    ```
    wsl --install -d Ubuntu-24.04
    ```
    - **Create** a user account when prompted:
      - **Choose** any username and password.
      - **Remember** these credentials for future steps.

    > **Once the installation is complete, you'll be in an Ubuntu shell. All further commands should be run within this shell. If you're not in the shell, open a PowerShell window and run** `wsl`.
  - **Update** package lists:
    ```
    sudo apt update
    ```


## 3. Install direnv
`direnv` is an environment switcher that loads and unloads environment variables depending on the current directory.
- **Install** `direnv`:
  ```
  sudo apt install direnv
  ```


## 4. Install Git LFS
Git Large File Storage (LFS) handles large files in Git repositories.
- **Install** `Git LFS`:
  ```
  sudo apt install git-lfs
  git lfs install
  ```


## 5. Configure Git to use SSH
Setting up SSH keys allows you to authenticate with GitHub securely. **For more details, see** [GitHub's official SSH documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).
- **Generate** a new `SSH key`:
  ```
  ssh-keygen -t rsa
  ```
  - **Press** `Enter` to accept the default save location.
  - **Press** `Enter` to select no passphrase. Press `Enter` again to confirm no passphrase.
- **Copy** your public `SSH key`:
  ```
  cat ~/.ssh/id_rsa.pub
  ```
  - **Select** and copy the entire output.
- **Add** the `SSH key` to your GitHub account:
  - **Log in** to GitHub.
  - **Click** your avatar and select `Settings`.
  - **Navigate** to `SSH and GPG keys` in the left-hand menu.
  - **Select** `New SSH key`.
  - **Paste** the copied key into the `Key` field.
  - **Set** a `Title` (e.g., `"WSL SSH key"`).
  - **Click** `Add SSH key`.


## 6. Clone the [Slicer-2 Repository](git@github.com:ORNLSlicer/Slicer-2.git)
- **Create** a directory for the repository (e.g., `~/develop`).
  ```
  mkdir ~/develop
  cd develop
  ```
- **Clone** the repository:
  ```
  git clone git@github.com:ORNLSlicer/Slicer-2.git
  ```
  > **If prompted, type `yes` to continue connecting. For authentication issues, refer to the** [Connection Issues](Troubleshooting.md#connection-issues).


## 7. Set Up the WSL2 Environment
- **Navigate** to the scripts directory:
  ```
  cd ~/develop/pathcompiler/buildsystem/scripts
  ```
- **Run** the setup script:
  ```
  bash setup-ubuntu.sh
  ```
  > **This installs the compiler toolchain and other tools. Accept default options unless you have specific needs.**
- **Fix** cursor size issue in **WSL2** (optional):
  ```
  bash wsl-mouse-fix.sh
  ```

## 8. Set Up Visual Studio Code
- **Install VSCode**:
  - **Download** and install [Visual Studio Code](https://code.visualstudio.com/download) (`User Installer for Windows`).
- **Launch VSCode**.
- **Open** the project in **WSL**:
  - **Click** the green `Open a Remote Window` icon in the bottom-left corner.
  - **Select** `WSL` or `Connect to WSL`.
  - **Open** the Slicer-2 folder:
    - **Click** `File > Open Folder`.
    - **Navigate** to `/home/<username>/develop/Slicer-2/`.
- **Install** the **Recommended Extensions**:
  - **Click** the `Extensions` icon on the left-hand menu.
  - **Search** `@recommended` to display all recommended extensions for the workspace.
  - **Click** the cloud `Install Workspace Recommended Extensions` icon to the right of `WORKSPACE RECOMMENDATIONS`.
  - **Ensure** the following extensions are installed before continuing:
    - `C++ TestMate`
    - `Clang-Format`
    - `clangd`
    - `CMake Tools`
    - `direnv`
    - `EditorConfig for VS Code`
    - `github.copilot` (optional)
    - `LLDB DAP`
    - `Nix`
    - `WSL`


## 9. Build and Run Slicer-2
- **Configure** the **Nix Environment**:
  - **Open** a new terminal in **VSCode**:
    - **Click** `Terminal > New Terminal`.
  - **Run**:
    ```
    nix develop
    ```
    > **Wait for downloads/builds to complete. This may take some time.**
- **Configure** the **LLDB Debugger**:
  - **Find** the path to `lldb-dap`:
    ```
    which lldb-dap
    ```
  - **Copy** the output path.
  - **Set** the executable path in **VSCode**:
    - **Navigate** to the `LLDB DAP` extension in the `Extensions` tab.
    - **Click** the gear `Manage` icon and select `Settings`.
    - **Paste** the copied path into `Lldb-dap: Executable-path`.
- **Build and Launch Slicer-2**:
  - **Click** the `Build` icon in the bottom-left corner, and select `Generic (llvm-ninja)`.
  - **Navigate** to the `PROJECT OUTLINE` menu in the `CMake` tab.
  - **Select** an executable to set as the Build/Launch target. A good first choice is the examples executable.
    - **Right-click** `examples (Executable)`.
    - **Select** `Set as Build Target` and `Set as Launch/Debug Target`.
  - **Click** `Run > Start Debugging`.
    > **Close each demo window to proceed to the next.**


---
\
If you ran into any issues with these instructions, please create an [issue](https://github.com/ORNLSlicer/Slicer-2/issues) detailing the errors/points of confusion you encountered.