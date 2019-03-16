The Extron SIS driver can control any device using the Extron SIS protocol over RS-232 or Ethernet.  You will need a USB-to-RS232 adapter or cable, or a network connection.

# Configuration

```js
"$id": {
    "title": "$title",
    "driver": "extron",
    "config": {
        "maxInputs": $maximumInputs,
        "maxOutputs": $maximumOutputs,
        "tty": "$switchSerialDevicePath"
        "host": "$switchIpAddress"
    }
}
```

- `$id`: The ID under which the switch will be referenced when defining ties.
- `$title`: A optional title for the switch.
- `$maximumInputs`: The maximum number of inputs supported by the switch.
- `$maximumOutputs`: The maximum number of outputs supported by the switch.
- `$switchSerialDevicePath`: **If using** RS-232/serial connection, the path to the virtual or actual COM port.
- `$switchIpAddress`: **If using** LAN/network connection, the IP address for the switch.

# Using LAN

The driver does not support password protected switches. For security, it is best to directly connect the switch and the Raspberry Pi together via a CAT5 or better cable, and set the static address for the Ethernet interface, and reset the Extron switch to factory condition.

## Static IP

The best way to set a static IP address is to use the DHCP Client Daemon (_dhcpcd_) method and give your `eth0` port an IP address in the range of `192.168.254.10` to `192.168.254.100`.  See [this forum post](https://www.raspberrypi.org/forums/viewtopic.php?t=191140) on the Raspberry Pi forum for more information.

Using this method may also require configuring Avahi to ignore the `eth0` interface if you are using multicast DNS/zeroconf for the connecting to your Raspberry Pi using its hostname.  See [the Avahi configuration man page](https://linux.die.net/man/5/avahi-daemon.conf) for information on using `deny-interfaces`.