SantosGUI is a Python application that uses PyQt for GUI elements. It is recommended to run this project with `conda`.

There are three steps to installation: [conda installation](#conda-installation), [dependency installation](#dependency-installation), and [codec installation](#video-codec-installation).

# Conda Installation

First, we have to install conda and dependencies. Follow the directions for Unix, or Windows. (Unix includes macOS).

## Unix

The recommended way to run this project on Unix is using Miniconda. You can install Miniconda from [here](https://conda.io/miniconda.html). Be sure to install the Python 2.7 version. Install it to `~/miniconda2` when prompted and let the installer prepend the location to your PATH. Install with `bash Miniconda2-latest-Linux-x86_64.sh`, DO NOT USE `sudo`.

For the next steps, you may need to restart Terminal, or reload `~/.bashrc` by executing `. ~/.bashrc`.

## Windows

The recommended way to run this project on Windows is using Anaconda. You can install Anaconda from [here](https://www.continuum.io/downloads#windows). Be sure to install the Python 2.7 version. Install it to `C:\Anaconda2`.

# Dependency Installation

Next, you must install dependencies. These instructions install dependencies using `conda` into a conda environment that you must run the project in. If you follow these instructions, it will create an environment named 'santosgui'. You can replace the name 'santosgui' with any other name throughout these instructions.

## Bash Shell

You can follow these instructions if you have a bash shell (i.e. are on Unix, or are on Windows and have either Git Bash or Windows Subsystem for Linux). Run the following command to create and activate the conda environment for the project:

```
bash install_conda_deps.sh santosgui
```

## Windows Command Prompt

If you are on Windows and don't have a Bash shell, you will have to create the conda environment yourself (or install Git Bash). To do this, run the following command:

```
conda env create -f envs/env_windows.yml -n santosgui
```

# Video Codec Installation

## Windows

In order for Qt to play videos on Windows, you will need to install video codecs. This is a known problem and intended behavior of Qt, as seen [here](https://bugreports.qt.io/browse/QTBUG-51692). Installing the codec [here](http://www.codecguide.com/download_k-lite_codec_pack_basic.htm) will fix this issue. You can leave all of the default settings (but be sure not to install their bloatware!).

## Ubuntu/Debian

To install codecs for playing movies, run the following commands from command line:

```
sudo apt-get install gstreamer1.0-libav gstreamer1.0-plugins-bad-videoparsers
```
