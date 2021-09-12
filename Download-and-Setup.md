# 1. Setup Environment (Pre-requisites packages)

Setting up the environment is different on each Operating System which HyperUBot does support. Follow the guide step by step to setup HyperUBot properly on your device. Make sure you follow the step meant for your Operating System!

> **[Python 3.8](https://www.python.org/) or newer is always required regardless on which Operating System you will setup HyperUBot**

## Android

To run HyperUBot you will need the Termux application for your Android device from [Google Play Store](https://play.google.com/store/apps/details?id=com.termux&hl=en) (deprecated) or [F-Droid](https://f-droid.org/packages/com.termux/). Requried Android version depends on the Termux application (current Termux release requires at least Android 7.0+). More information about Termux [here](https://termux.com/).

If you setup Termux on your Android device successfully, run the following command in Termux terminal:\
`pkg update && pkg install python git rust neofetch ffmpeg flac wget`

## Arch Based Distros (Native Linux)

Start the terminal and execute the following command:\
`sudo pacman -Sy python3 python-pip git neofetch ffmpeg flac`

## Debian Based Distros (Native Linux, WSL)

Start the terminal and execute the following command:\
`sudo apt-get update && sudo apt-get install python3 python3-pip git neofetch ffmpeg flac net-tools`

The prefered distros to work are `Ubuntu 18.04` and `Ubuntu 20.04` (flavours like Kubuntu, Xubuntu and Lubuntu, and variants like Linux Mint, work too!), but other Debian based distros (including Debian itself) should work.

## Red Hat Based Distros (Native Linux)

Start the terminal and firstly, add rpmfusion packages, so we can install the ffmpeg codec:

`sudo dnf -y install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm && sudo dnf -y install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm`

Secondly, to install all the other packages, run the following command:

`sudo dnf install python3 git neofetch ffmpeg flac python3-wheel curl wget`

The prefered distro to work is `Fedora 33` or later, however `Fedora Spins` and other RHEL based distros should work as well.

## macOS

You will need the [Homebrew Package Manager](https://brew.sh/) for macOS. It is easy to setup, as explained in the front page of their website.

If you setup the Homebrew Package Manager successfully, run the following command in terminal:\
`brew install git python3 ffmpeg flac nano neofetch`

> Note: HyperUBot has only been tested in macOS Mojave 10.14.X, macOS Catalina 10.15.X and macOS Big Sur 11.0.X, so these are the only supported versions, make sure you are running one of them!

## Windows (PowerShell)

The following apps are required to be installed first:
- The Scoop Package Manager for Windows (For the extra packages - [link and instructions here](https://scoop.sh/))
- [Git for Windows](https://git-scm.com/) (Install it with the default values, should be enough)
- [7zip](https://www.7-zip.org/) or similar unzipper app

Start PowerShell and execute the following command:\
`scoop install git neofetch ffmpeg-shared flac`

> Note: Make sure you are running Windows 10, as only Windows 10 is supported. This has only been done in Windows 10 2004 too, so it is recommended to use that version only.

# 2. Download and install HyperUBot

The download and installation is pretty much the same on all POSIX (Linux, macOS, Android etc.) systems. Only users running Windows 10 have to follow different steps.

## POSIX systems

Execute step by step the following commands in your terminal:
1. `curl -H "Accept: application/json" https://api.github.com/repos/prototype74/HyperUBot/releases/latest | grep '"tarball_url"' | cut -d '"' -f4 | wget --output-document=HyperUBot.tar.gz -i -`
2. `mkdir HyperUBot` (create a new directory named `HyperUBot`)
3. `tar -xvf HyperUBot.tar.gz --directory HyperUBot --strip-components=1` (extract downloaded package to `HyperUBot` directory)
4. `rm HyperUBot.tar.gz` (delete downloaded package; optional)

If the download and extract went fine you should have a folder named `HyperUBot` in the current working directory with all it's contents in it.

Change the directory to `HyperUBot` by executing the following command:\
`cd HyperUBot`

## Windows

Here you will need your web browser, the 7-Zip app (you installed before) and PowerShell.

1. Get the latest release from here: https://github.com/prototype74/HyperUBot/releases/latest. Make sure you download it as ZIP `Source code(zip)`
2. Create a new folder and name it `HyperUBot`. It doesn't matter where you create the folder but still it is recommended to keep it somewhere in `C:\Users\YourPCname\` or `C:\Users\YourPCname\Desktop` to find it easier later. **Remember the full path!** You can copy the path from **Windows Explorer Path Bar**.
3. Find the downloaded ZIP package and extract it's contents to `HyperUBot` folder. **Important: Make sure you just extract the contents from the root directory (should be named as `HyperUBot-vX.X.X` or `prototype74-HyperUBot-XXXXXX`) inside the ZIP and not the root directory itself as we just need the contents inside the root directory**
4. Delete the downloaded ZIP (optional)

In PowerShell: change to HyperUBot's directory using `cd` command e.g. `cd C:\Users\YourPCname\Desktop\HyperUBot`

# 3. HyperUBot's Setup Assistant

The Setup Assistant guides you through all required processes to run HyperUBot properly on your device such as creating the configuration files, getting your `API Key` and `API Hash`, generating a `String session`, installing the pip requirements etc. Execute the following command to start the Setup Assistant:

- **POSIX systems**: `python3 setup.py` (or `python3.8 setup.py` on some distros)
- **Windows**: `python setup.py`

![](https://github.com/prototype74/HyperUBot/wiki/resources/setup.png)

After the processes were successful, the Setup Assistant will offer you an option to start HyperUBot now or later (not on Windows). Start it as HyperUBot prepared a welcome message for you after your first setup, don't worry it won't bite :)

# 4. Start HyperUBot

Missed the start in Setup Assistant? Don't worry, you can always start HyperUBot by locating to HyperUBot's directory in your Terminal and executing the following command:

- **POSIX systems**: `python3 -m userbot` (or `python3.8 -m userbot` on some distros)
- **Windows**: `python -m userbot`

![](https://github.com/prototype74/HyperUBot/wiki/resources/hyperubot_terminal.png)

> Enjoy HyperUBot!

---
_Issues found? Use the [issues tracker](https://github.com/prototype74/HyperUBot/issues) in this repository. Questions? Chat with us in our [Telegram group](https://t.me/HyperUBotSupport)!_