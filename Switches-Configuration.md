The `switches` sections of the configuration files contains key-value-pairs that identify the switches and monitor to be controlled.  Each key is used to identify the switch or monitor when defining input and output ties for a device in the [`devices`](./Devices-Configuration) section.

For more information on supported switches and monitors, see [Switches and Monitors](./Switches-and-Monitors)

An example of this section for an Extron Crosspoint RGBHVA matrix switch and a Sony BVM D-series monitor could be:

```js
{
  "switches": {
    "bvm": {
      "title": "Sony BVM-D24E1WU",
      "driver": "sony-bvm-d",
      "config": {
        "tty": "ttyUSB0"
      }
    },
    "extron": {
      "title": "Extron Crosspoint Plus 128HVA with DSVP",
      "driver": "extron",
      "config": {
        "maxInputs": 12,
        "maxOutputs": 8,
        "tty": "ttyUSB1"
      }
    }
  },
  // ...
}
```

# Basics

Each entry must have a `driver` and `config` property which identifies the driver for the switch or monitor and configuration data to talk with the it.  A `title` is optionally available to give the switch or monitor a friendlier name.
