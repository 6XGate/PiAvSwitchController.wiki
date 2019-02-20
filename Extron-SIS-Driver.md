The Extron SIS driver can control any device using the Extron SIS protocol over RS-232.  You will need a USB-to-RS232 adapter or cable.

# Configuration

```js
"$id": {
    "title": "$title",
    "driver": "sony-bvm-d",
    "config": {
        "maxInputs": $maximumInputs,
        "maxOutputs": $maximumOutputs,
        "tty": "$extron"
    }
}
```

- `$id`: The ID under which the switch will be referenced when defining ties.
- `$title`: A optional title for the switch.
- `$maximumInputs`: The maximum number of inputs supported by the switch.
- `$maximumOutputs`: The maximum number of outputs supported by the switch.
- `$devicePath`: The path to the virtual or actual COM port.
