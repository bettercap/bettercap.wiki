Change the selected interface mac address.

| command | description |
|---------|-------------|
| `mac.changer on` | Start the mac changer module. |
| `mac.changer off` | Stop the mac changer module and restore the original mac address. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `mac.changer.iface` | `<interface name>` | Name of the interface to use. | 
| `mac.changer.address` |  `<random mac>` | Hardware address to apply to the interface. |