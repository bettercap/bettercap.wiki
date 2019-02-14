This module is responsible for Bluetooth Low Energy devices discovery.

**Commands**

| command | description |
|---------|-------------|
| `ble.recon on` | Start Bluetooth Low Energy devices discovery. |
| `ble.recon off` | Stop Bluetooth Low Energy devices discovery. |
| `ble.show` | Show discovered Bluetooth Low Energy devices. |
| `ble.enum MAC` | Enumerate services and characteristics for the given BLE device. |
| `ble.write MAC UUID HEX_DATA` | Write the `HEX_DATA` buffer to the BLE device with the specified `MAC` address, to the characteristics with the given `UUID`. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `ble.show.filter` | |  Defines a regular expression filter for `ble.show`.|
| `ble.show.sort` | `rssi asc` | Defines sorting field (`rssi`, `mac`, or `seen`) and direction (`asc` or `desc`) for `ble.show`. |
| `ble.show.limit` | `0` | If greater than zero, defines limit for `ble.show`. |

**Examples**

Connect, enumerate and read characteristics from the BLE device `04:52:de:ad:be:ef`:

    > ble.enum 04:52:de:ad:be:ef

Write the bytes `ff ff ff ff ff ff ff ff` to the BLE device `04:52:de:ad:be:ef` on its characteristics with UUID `234bfbd5e3b34536a3fe723620d4b78d`:

    > ble.write 04:52:de:ad:be:ef 234bfbd5e3b34536a3fe723620d4b78d ffffffffffffffff

**Known Issues**

* [ble.enum only works one time per execution](https://github.com/bettercap/bettercap/issues/163)
* [incomplete support for macOS](https://github.com/bettercap/bettercap/issues/74)
* Just not supported on Windows.