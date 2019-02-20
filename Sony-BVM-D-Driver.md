The Sony BVM-D driver can control any Sony BVM D-series monitor over RS-485.  You will need a USB-to-RS485 adapter or cable, and likely a special homemade adapter cable.

# Making the Adapter Cable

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
