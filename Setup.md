# System requirements

## Requirements tools

- Essential softwares to work.
    1. [x] Bash.
    1. [x] cURL.
    1. [x] GNU CoreUtils.
    1. [x] [Festival]().
    1. [x] Linux kernel.
    1. [x] Pip3.
    1. [x] PyAudio.
    1. [x] Python >= 3.10 version.
    1. [x] PyYaml library.
    1. [x] [Shell Script Library](https://github.com/henrikbeck95/shell_script_library).
    1. [x] SpeechRecognition library.
    1. [x] Yaml-1.3 library.

## Setup dependencies

### Festival dependency

- ArchLinux
	> $ `sudo pacman -S festival festival-english festival-us python-pyaudio`
    <!--
    > $ `paru -S python-pyttsx3`
    -/->

<!--
- Debian
	> $ `sudo apt-get install festival`
-->

- Fedora <!--PyAudio-->
    > $ `sudo dnf install festival`

<!--
- Ubuntu
	> $ `sudo apt-get install festival`
-->

### **Shell Script Library** dependency

1. Download release latest version
    > $ `curl -fsSL github.com/henrikbeck95/shell_script_library/releases/latest/download/shell-script-library -O`

1. Move the **Shell Script Library** where your path environment can be loaded properly.
    - Moving the **Shell Script Library** into your system path
        > $ `mv ./shell-script-library /usr/local/bin/shell-script-library`

    - Moving the **Shell Script Library** into your local path
        > $ `mv ./shell-script-library $HOME/.local/bin/shell-script-library`

1. Give the executable permission
    > $ `chmod +x /usr/local/bin/shell-script-library`

# Setup for **Shell Script Library** developer

This tutorial is dedicated for this project contributors.

## Installing

### Python libraries

1. Install Python libraries
    > $ `pip3 install SpeechRecognition`

    > $ `pip3 install pyyaml`

    > $ `pip3 install yaml-1.3`

    > $ `pip3 install setuptools`

    > $ `pip3 install wheel`

    > $ `pip3 install twine`

### **VAL**

- Clone **VAL** repository from GitHub.
    > $ `git clone --branch development https://github.com/henrikbeck95/voice_assistant_linux.git`

## Usage

1. Run it.
    > $ `python3 ./voice_assistant_linux/src/__init__.py`

## Packing to PiPy repository

1. Build the package for PyPi
    > $ `python3 setup.py sdist bdist_wheel`

1. Upload the package to PyPi repository
    > $ `twine upload dist/*`

<!--
cp ./src/speaking.sh ./build/lib/src/speaking.sh

cp ./src/settings.yml ./build/lib/src/settings.yml

cp ./src/libs/shell-script-library ./build/lib/src/libs/shell-script-library
-->

# Setup for normal users

This tutorial is dedicated for anyone who just want to install the **VAL** manually.

## Installing

1. Install **VAL** from PyPi repository
    > $ `pip3 install voice-assistant-linux`

<!--
## Usage

1. Run a single command. For example:
    > $ `voice-assistant-linux`
-->

## Uninstalling

1. Uninstall from PyPi repository
    > $ `pip3 uninstall voice-assistant-linux`