# About PiAvSwitchController

PiAvSwitchController was created to help retro gamers who use professional AV matrix switches and monitors by handling the setup of these devices to the right channels and ties when getting ready to game.

An sample setup may contain several game consoles connected to an Extron Crosspoint matrix switch that routes output to a Sony BVM or PVM series mointor. These setups can require lots of tie changes (if all console audio needs to go to just one output that may not be the same video output) on the switch, and selecting the right channel on the monitor.

## Installation

Installation is fairly straight forward. After setting up your Raspberry Pi with Raspian, you will need to open a terminal and clone program from [GitHub](https://github.com/6XGate/PiAvSwitchController).  You will want to clone it somewhere in your home directory (displayed as `~` on the shell prompt). The latest release can always be clone from the master branch.

- `cd ~ ; git clone https://github.com/6XGate/PiAvSwitchController.git PiAvSwitchController`

You can also get the latest updates by entering the **PiAvSwitchController** directory and pulling the latest changes.

- `cd ~/PiAvSwitchController ; git pull origin --prune`

## Setup

How you setup up **PiAvSwitchController** with a Raspberry Pi will mostly personal preference but, you must have a touchscreen attached to the Raspberry Pi.  I would recommend the official touchscreen.  You will likely also want a case for your setup that can hold both the Raspberry Pi and the touchscreen.  For that, I would recommend the _SmartPi Touch_ if you are using the official touchscreen.

You will also need some additional devices to connect you Raspbeery Pi to the swtiches and monitors.  You will need to read the setup documentation for the device from [Switches and Monitors](./Switches-and-Monitors)

## Configuration

Configuration of the program is handled by a JSON based configuration file that is stored within the program data itself.  It must be placed in the `config` directory under the main directory containing the program `piavswictrl.py`.

The configuration file is separated into three different sections.

- [Switches](./Switches-Configuration); under `switches`, an object that describes the switches and monitor to be controlled.
- [Devices](./Devices-Configuration); under `devices`, an array that lists the devices connected to the switches and monitor.

## First Run

Once you've install the program and set it up, you will need to run it at least once. From an open terminal, go to where you cloned the program and run it:

- `cd ~/PiAvSwitchController ; ./piavswictrl.py &

Once it starts, it will install any necessary dependencies, which may require your system password, and ask if you to automatically start it with your Raspberry Pi. After that, you are good to go.