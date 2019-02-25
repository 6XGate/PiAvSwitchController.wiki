# About PiAvSwitchController

PiAvSwitchController was created to help retro gamers who use professional AV matrix switches and monitors by handling the setup of these devices to the right channels and ties when getting ready to game.

An sample setup may contain several game consoles connected to an Extron Crosspoint matrix switch that routes output to a Sony BVM or PVM series mointor. These setups can require lots of tie changes (if all console audio needs to go to just one output that may not be the same video output) on the switch, and selecting the right channel on the monitor.

## Installation

### Requirements

Installation is fairly straight forward. After setting up your Raspberry Pi with Raspian, you will need to open a terminal.  Once the terminal is open, you must first install the dependencies for **PiAvSwitchController**.

- `sudo apt install python3-pil.imagetk -y`

### Pi A/A Switch Controller

After the dependencies are installed, you will need to clone the project somewhere in your home directory (displayed as `~` on the shell prompt). The latest release can always be clone from the master branch.

- `git clone https://github.com/6XGate/PiAvSwitchController.git PiAvSwitchController`

You can also get the latest updates by entering the **PiAvSwitchController** directory and pulling the latest changes.

- `git pull origin --prune`

### Automatic Start on Boot

To start the software after the system is fully booted, you will first need to copy the `piavswictrl.desktop` file from `extras` into `~/config/autostart/`. After you copy the file, you will need to update some fields in the file. Open the file and change the line starting with `Exec`, replacing _`$InstallLocation`_ with the path to the directory where **PiAvSwitchController** is cloned,  to read as follows:

> `Exec=/usr/bin/env python3 $InstallLocation/piavswictrl.py`

## Setup

How you setup up **PiAvSwitchController** with a Raspberry Pi will mostly personal preference but, you must have a touchscreen attached to the Raspberry Pi.  I would recommend the official touchscreen.  You will likely also want a case for your setup that can hold both the Raspberry Pi and the touchscreen.  For that, I would recommend the _SmartPi Touch_ if you are using the official touchscreen.

You will also need some additional devices to connect you Raspbeery Pi to the swtiches and monitors.  You will need to read the setup documentation for the device from [Switches and Monitors](./Switches-and-Monitors)

## Configuration

Configuration of the program is handled by a JSON based configuration file that is stored within the program data itself.  It must be placed in the `config` directory under the main directory containing the program `piavswictrl.py`.

The configuration file is separated into three different sections.

- [Switches](./Switches-Configuration); under `switches`, an object that describes the switches and monitor to be controlled.
- [Devices](./Devices-Configuration); under `devices`, an array that lists the devices connected to the switches and monitor.
