## Objective
Set up Windows Subsystem for Linux and install Ubuntu for bioinformatics analysis.

## Background
A lot of software for bioinformatics is Linux-only. Windows Subsystem for Linux (WSL) allows us to continue working primarily in a Windows environment, and only accessing Linux when needed. Ubuntu is one of the most commonly used distros that are available, and therefore much of the bioinformatics software that is developed has been tested on Ubuntu.

## Protocol
1. Ensure that you have administrator access to the computer that you would like to install WSL on.
2. Open an administrator PowerShell or Windows Command prompt window and run the following command:
```powershell
wsl --install
```

This should automatically install the Ubuntu distro as well. If not, run this command:
```powershell
wsl --install -d Ubuntu
```