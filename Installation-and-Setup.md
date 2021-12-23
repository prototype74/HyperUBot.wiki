This page will guide you to install and run HyperUBot on your device easily.
However keep in mind that at least Python v3.8 will be required regardless on 
which platform you want to host HyperUBot.

<u>**Table of contents**</u>

- [Install HyperUBot](#1-install-hyperubot-remotely)
  - [POSIX Systems](#installation-on-posix-systems-local)
  - [Windows](#installation-on-windows-local)
  - [Setup in Docker](#setup-in-docker-cloud-platform-or-local)
  - [Misc: Tested Platforms](#tested-platforms-and-their-versions-by-us)
- [HyperUBot's Setup Assistant](#2-hyperubots-setup-assistant-not-so-optional)
- [Start HyperUBot](#3-start-hyperubot)

# 1. Install HyperUBot! Remotely?

![](https://github.com/prototype74/HyperUBot/wiki/resources/installer.png)

We made simple installers for both **POSIX** and **Windows** platforms which 
are remotely executable. 
**POSIX systems are Alpine Linux, Android, Arch distros, Debian distros, Red Hat distros and macOS**. 
The aim of these installers are to save up much time to the user by just 
running one command instead of 4 or 5 commands. The installers however are 
aimed for local installation only. If you decide to run HyperUBot in Docker, 
jump to [Setup in Docker](#setup-in-docker-cloud-platform-or-local) section.

> **Note**: the installation time depends on your device performance: the 
faster your device's performance is the faster the installation will be!

## Installation on POSIX systems (local)
> **Notes before you proceed**:
> - **Android** users need the Termux application from 
[Google Play Store](https://play.google.com/store/apps/details?id=com.termux&hl=en) 
(deprecated) or [F-Droid](https://f-droid.org/packages/com.termux/). 
Requried Android version depends on the Termux application (current Termux 
release requires at least Android 7.0+). More information about Termux [here](https://termux.com/).
> - **macOS** users will require [Xcode](https://developer.apple.com/xcode/) 
as it is required for [Homebrew](https://brew.sh/)
> - It may be possible that not all distros come with `cURL` preinstalled. If 
it's not installed, install it first as the command below will fail without `cURL`!
> - On some platforms the installer will require `sudo` to install the pre-requisites 
packages

Run the following command in your terminal to finally start to install HyperUBot:
```shell
bash -c "$(curl -fsSL https://raw.githubusercontent.com/prototype74/HyperUBot/master/installer.sh)"
```

## Installation on Windows (local)
> **Notes before you proceed**:
> - If you want to setup HyperUBot on **Windows Subsystem for Linux** follow 
the POSIX systems section above instead!
> - Make sure you have at least Python 3.8 installed. If you don't have Python 
installed at all, you can get it from [https://www.python.org](https://www.python.org) 
or from [Microsoft Store](https://www.microsoft.com/en-us/search/shop/Apps?q=Python+Software+Foundation).
> - At least PowerShell 5 is required

Check first in PowerShell if the Execution Policy is not `Restricted`:
```PowerShell
Get-ExecutionPolicy
```
If it prints `Restricted` then change it to `RemoteSigned`:
```PowerShell
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
```
The Execution Policy has to be `RemoteSigned` as it's required for the 
[Scoop Package Manager](https://scoop.sh/) to allow us to install the required 
pre-requisites packages for HyperUBot. If you installed Python successfully and 
the Execution Policy is set to `RemoteSigned`, run the following command in 
PowerShell to finally start to install HyperUBot:
```PowerShell
powershell -noexit "Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/prototype74/HyperUBot/master/installer.ps1')"
```

If you want to change the Execution Policy back to `Restricted` (optional):
```PowerShell
Set-ExecutionPolicy Restricted -scope CurrentUser
```

## Setup in Docker (cloud platform or local)

If you're interested to install HyperUBot in an isolated environment instead, 
you can do so by installing the userbot in docker. HyperUBot does work in any 
platform that supports docker **regardless** if it's a cloud platform or your 
local machine. However, the following steps are **focused** to local installation 
as cloud platforms may have their own way to setup docker. List them all here 
would be too much. So if you decide to host HyperUBot in a cloud platform, 
research first about how docker works on that cloud platform before you continue!

### Get the latest release on POSIX Systems

**Before you proceed**: Make sure you have `curl` and `tar` installed!\
Run the following commands **one by one** in your terminal to download and unpack 
the latest stable release from GitHub:

```shell
get_release=$(curl -H "Accept: application/json" "https://api.github.com/repos/prototype74/HyperUBot/releases/latest")
```

```shell
tar_pkg=$(grep '"tarball_url"' <<< "$get_release" | cut -d '"' -f4)
```

```shell
curl -L "$tar_pkg" --output ./HyperUBot.tar.gz
```

```shell
mkdir HyperUBot
```

```shell
tar -xf ./HyperUBot.tar.gz --directory ./HyperUBot --strip-components=1
```
optional:
```shell
rm -f ./HyperUBot.tar.gz
```

Done! Check if HyperUBot has been downloaded successfully by running the following 
command in terminal:
```shell
ls -l HyperUBot
```

If so change the current directory to `HyperUBot`
```shell
cd HyperUBot
```

### Get the latest release on Windows

Run the following commands **one by one** in PowerShell to download and unpack 
the latest stable release from GitHub:

```PowerShell
$get_release = Invoke-WebRequest -Uri "https://api.github.com/repos/prototype74/HyperUBot/releases/latest"
```

```PowerShell
$json_obj = ConvertFrom-Json $([String]::new($get_release.Content))
```

```PowerShell
$tar_pkg = $json_obj.tarball_url
```

```PowerShell
Invoke-WebRequest $tar_pkg -OutFile .\HyperUBot.tar.gz
```

```PowerShell
New-Item -Path . -Name "HyperUBot" -ItemType "directory"
```

```PowerShell
tar -xf .\HyperUBot.tar.gz --directory .\HyperUBot --strip-components=1
```

optional:
```PowerShell
Remove-Item -Path .\HyperUBot.tar.gz -Force
```

Done! Check if HyperUBot has been downloaded successfully by running the following 
command in terminal:
```PowerShell
Get-ChildItem -Path .\HyperUBot
```

If so change the current directory to `HyperUBot`
```PowerShell
Set-Location .\HyperUBot
```

### Build docker image or container

To build the docker image/container, make sure you're in HyperUBot's root directory 
then run the following command in your terminal:

```shell
docker build -t hyperubot .
```

### Run docker image or container

To run the docker image/container run the following command in your terminal:

```shell
docker run -it hyperubot
```

> Note: the options -i and -t are important to allow user inputs!

## Tested platforms (and their versions) by us

Just in case you're interested on which platforms we did run HyperUBot:
- AlmaLinux 8.4
- Alpine Linux 3.14.2
- Alpine Linux 3.15.0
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
- Manjaro 21.1.5
- Ubuntu 18.04 LTS
- Ubuntu 19.04
- Ubuntu 20.04 LTS
- Ubuntu 21.04
- Windows 10 Home (PowerShell 5.1)
- Windows 11 Home (PowerShell 5.1)
- Windows 11 Pro (PowerShell 5.1)
- Windows Subsystem for Linux (Ubuntu 20.04 LTS)

# 2. HyperUBot's Setup Assistant (not so optional?)

The Setup Assistant guides you through all required processes to run HyperUBot 
properly on your device such as creating the configuration files, getting your 
`App api_id` and `App api_hash`, generating a `String session`, installing the 
pip requirements etc. If you skipped, cancelled or whatever the Setup Assistant 
after the installation you can always start it again by locating to HyperUBot's 
directory and run the following command in terminal:

- **Docker**: Run docker image/container then select `Setup Assistant`
- **POSIX systems**: `python3 setup.py` (if it fails, try it by python version e.g. `python3.8 setup.py`)
- **Windows**: `python setup.py`

![](https://github.com/prototype74/HyperUBot/wiki/resources/setup.png)

After the processes were successful, the Setup Assistant will offer you an 
option to start HyperUBot now or later (not on Windows). Start it as HyperUBot 
prepared a welcome message for you after your first setup!

# 3. Start HyperUBot

Missed the start in Setup Assistant too? Don't worry, you can always start 
HyperUBot by locating to HyperUBot's directory in your Terminal and running the 
following command:

- **Docker**: Run docker image/container then select `Start HyperUBot`
- **POSIX systems**: `python3 -m userbot` (if it fails, try it by python version e.g. `python3.8 setup.py`)
- **Windows**: `python -m userbot`

![](https://github.com/prototype74/HyperUBot/wiki/resources/hyperubot_terminal.png)

> Enjoy HyperUBot!

---

_Issues found? Use the [issues tracker](https://github.com/prototype74/HyperUBot/issues) in this repository. Questions? Chat with us in our [Telegram group](https://t.me/HyperUBotSupport)!_