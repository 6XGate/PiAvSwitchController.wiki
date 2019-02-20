Devices that will be connected to the setup to be tied to the final output, such a monitor, are listed in the `devices` section of the configuration file.  This is an array of objects.

# Basics

The basic required information for a device object is `title` and optionally an `image`.  The `title` is a friendly name for the device, and if no image is specified, the label of the button for the device.  An `image` may be specified that will be displayed on the button for the device.

# Ties

Ties are the inputs and outputs needed to route the signal of a device, such as a game console, to a final output point, such as a monitor.  Ties are defined under the `ties` property and are a set of keyed objects defining which input and output the switch or monitor must be on to property route the device.

Each key in a tie references a defined switch or monitor in the [`switches`](./Switches-Configuration) section.  The must have an `input` property for the input channel.  If the switch has multiple outputs, an `output` property must be defined.  This output may simply be a channel.  But, if audio can be routed separately from video, and this is desired, the value may be an object with an `audio` and `video` channel property.

# Example

An example of a single device defined for a setup with a Sony BVM and an Extron Crosspoint could be:

```js
{
  // ...
  "devices": [
    {
      "title": "Nintendo",
      "image": "./images/nes.png",
      "ties": {
        "bvm": {
          "input": 4
        },
        "extron": {
          "input": 9,
          "output": {
            "video": 4,
            "audio": 1
          }
        }
      }
    },
    // ...
  ]
}
```