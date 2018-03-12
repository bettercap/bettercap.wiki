The `wifi.*` modules work with a WiFi interface supporting monitor mode and packet injection and they are used to monitor and perform wireless attacks on 802.11.

**Commands**

| command | description |
|---------|-------------|
| `wifi.recon on` | Start 802.11 wireless base stations discovery. |
| `wifi.recon off` | Stop 802.11 wireless base stations discovery. |
| `wifi.recon BSSID` | Set 802.11 base station address to filter for. |
| `wifi.recon clear` | Remove the 802.11 base station filter. |
| `wifi.deauth BSSID` | Start a 802.11 deauth attack, if an access point BSSID is provided, every client will be deauthenticated, otherwise only the selected client. |
| `wifi.show` | Show current wireless stations list (default sorting by RSSI). |
| `wifi.recon.channel CHANNEL` | Comma separated list of channels to hop on. |
| `wifi.recon.channel clear` | Enable channel hopping on all supported channels. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `wifi.hop.period` | `250` | If channel hopping is enabled (empty `wifi.recon.channel`), this is the time in millseconds the algorithm will hop on every channel (it'll be doubled if both 2.4 and 5.0 bands are available). |
| `wifi.source.file` | | If set, the wifi module will read from this pcap file instead of the hardware interface. |
| `wifi.skip-broken` | `true` | If true, dot11 packets with an invalid checksum will be skipped. |

**Examples**

Use the [ticker](https://github.com/bettercap/bettercap/wiki/ticker) and `wifi.recon` modules to create a WiFi scanner (performing channel hopping on every supported frequency):

    > set ticker.commands "clear; wifi.show"; wifi.recon on; ticker on

Only recon on channels 1, 2 and 3:

    > wifi.recon on; wifi.recon.channel 1,2,3

Keep deauthing clients from the access point with BSSID `DE:AD:BE:EF:DE:AD` every five seconds:

    > set ticker.period 5; set ticker.commands "wifi.deauth DE:AD:BE:EF:DE:AD"; ticker on