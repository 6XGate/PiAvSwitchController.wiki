The Sony BVM-D driver can control any Sony BVM D-series monitor over RS-485.  You will need a USB-to-RS485 adapter or cable, and likely a special homemade adapter cable.

# Making the Adapter Cable

To connect a USB-to-RS485 to the DE-9 connector on the BVM, you will more than likely require an adapter cable be made to route the proper signals to the proper pins.

If your adapter has a break out, you will simply need to create a cable with a DE-9 break-out on one end and the other connected to the RS-485 break out.

[[https://raw.githubusercontent.com/wiki/6XGate/PiAvSwitchController/images/adapter-one-ended.svg]]

If your adapter has a DE-9 connector, you will need to create a cable with DE-9 connector on both ends.

[[https://raw.githubusercontent.com/wiki/6XGate/PiAvSwitchController/images/adapter-two-ended.svg]]

> TODO: Adapter cable information

# Configuration

```js
"$id": {
    "title": "$title",
    "driver": "sony-bvm-d",
    "config": {
        "tty": "$devicePath"
    }
}
```

- `$id`: The ID under which the monitor will be referenced when defining ties.
- `$title`: A optional title for the monitor.
- `$devicePath`: The path to the virtual or actual COM port.
