# 1. Install HyperUBot! Remotely?

We made simple installers for both **POSIX** and **Windows** platforms which are remotely executable. **POSIX systems are Android, Arch Linux, Debian distros, Red Hat distros and macOS**. The aim of these installers are to save up much time to the user by just running one command instead of 4 or 5 commands. To start the installation of HyperUBot follow the next section meant for your operating system.

![](https://github.com/prototype74/HyperUBot/wiki/resources/installer.png)

> **Note**: the installation time depends on your device performance: the faster your device's performance is the faster the installation will be!

## POSIX systems
> **Notes before you proceed**:
> - **Android** users need the Termux application from [Google Play Store](https://play.google.com/store/apps/details?id=com.termux&hl=en) (deprecated) or [F-Droid](https://f-droid.org/packages/com.termux/). Requried Android version depends on the Termux application (current Termux release requires at least Android 7.0+). More information about Termux [here](https://termux.com/).
> - **macOS** users will require [Xcode](https://developer.apple.com/xcode/) as it is required for [Homebrew](https://brew.sh/)
> - It may be possible that not all distros come with `cURL` preinstalled. If it's not installed, install it first as the command below will fail without `cURL`!
> - On some platforms the installer will require `sudo` to install the pre-requisites packages

Execute the following command in your terminal to finally start to install HyperUBot:
```shell
bash -c "$(curl -fsSL https://raw.githubusercontent.com/prototype74/HyperUBot/master/installer.sh)"
```

## Windows
> **Notes before you proceed**:
> - If you want to setup HyperUBot on **Windows Subsystem for Linux** follow the POSIX systems section above instead!
> - Make sure you have at least Python 3.8 installed. If you don't have Python installed at all, you can get it from [https://www.python.org](https://www.python.org) or from [Microsoft Store](https://www.microsoft.com/en-us/search/shop/Apps?q=Python+Software+Foundation).
> - **Visual Studio Build Tools with Desktop development with C++ component is required for some pip packages HyperUBot does need. If you don't have it installed, you can get it from [https://visualstudio.microsoft.com/visual-cpp-build-tools](https://visualstudio.microsoft.com/visual-cpp-build-tools)**
> - At least PowerShell 5 is required

Check first in PowerShell if the Execution Policy is not `Restricted`:
```PowerShell
Get-ExecutionPolicy
```
If it prints `Restricted` then change it to `RemoteSigned`:
```PowerShell
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
```
The Execution Policy has to be `RemoteSigned` as it's required for the [Scoop Package Manager](https://scoop.sh/) to allow us to install the required pre-requisites packages for HyperUBot. If you installed Python successfully and the Execution Policy is set to `RemoteSigned`, execute the following command in PowerShell to finally start to install HyperUBot:
```PowerShell
powershell -noexit "Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/prototype74/HyperUBot/master/installer.ps1')"
```

If you want to change the Execution Policy back to `Restricted` (optional):
```PowerShell
Set-ExecutionPolicy Restricted -scope CurrentUser
```

## Tested platforms (and their versions) by us

Just in case you're interested on which platforms we did run HyperUBot:
- AlmaLinux 8.4
- Android 7.1.1
- Android 8.0.0
- Android 9
- Android 10
- Android 11
- Arch Linux
- Fedora 33
- Fedora 34
- Linux Mint 20.2
- macOS Big Sur 11.6
- macOS Catalina 10.15.5
- Ubuntu 18.04 LTS
- Ubuntu 19.04
- Ubuntu 20.04 LTS
- Ubuntu 21.04
- Windows 10 Home (PowerShell 5.1)
- Windows 11 Pro (PowerShell 5.1)
- Windows Subsystem for Linux (Ubuntu 20.04 LTS)

# 2. HyperUBot's Setup Assistant (not so optional?)

The Setup Assistant guides you through all required processes to run HyperUBot properly on your device such as creating the configuration files, getting your `App api_id` and `App api_hash`, generating a `String session`, installing the pip requirements etc. If you skipped, cancelled or whatever the Setup Assistant after the installation you can always start it again by locating to HyperUBot's directory and execute the following command in terminal:

- **POSIX systems**: `python3 setup.py` (if it fails, try it by python version e.g. `python3.8 setup.py`)
- **Windows**: `python setup.py`

![](https://github.com/prototype74/HyperUBot/wiki/resources/setup.png)

After the processes were successful, the Setup Assistant will offer you an option to start HyperUBot now or later (not on Windows). Start it as HyperUBot prepared a welcome message for you after your first setup!

# 3. Start HyperUBot

Missed the start in Setup Assistant too? Don't worry, you can always start HyperUBot by locating to HyperUBot's directory in your Terminal and executing the following command:

- **POSIX systems**: `python3 -m userbot` (if it fails, try it by python version e.g. `python3.8 setup.py`)
- **Windows**: `python -m userbot`

![](https://github.com/prototype74/HyperUBot/wiki/resources/hyperubot_terminal.png)

> Enjoy HyperUBot!

---

_Issues found? Use the [issues tracker](https://github.com/prototype74/HyperUBot/issues) in this repository. Questions? Chat with us in our [Telegram group](https://t.me/HyperUBotSupport)!_