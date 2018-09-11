This module is enabled by default and is responsible for reading periodically the ARP cache in order to monitor for new hosts on the network.

**Commands**

| command | description |
|---------|-------------|
| `net.recon on` | Start network hosts discovery. |
| `net.recon off` | Stop network hosts discovery. |
| `net.show` | Show cache hosts list (default sorting by ip). |
| `net.show by seen` | Show cache hosts list (sort by last seen). |
| `net.show by sent` | Show cache hosts list (sort by sent packets). |
| `net.show by rcvd` | Show cache hosts list (sort by received packets). |
| `net.show ADDRESS` | Show information about a single IP address. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `net.show.meta` | `true` | If true, the net.show command will show all metadata collected about each endpoint. | 