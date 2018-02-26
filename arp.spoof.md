This module keeps spoofing selected hosts on the network using crafted ARP packets.

**Commands**

| command | description |
|---------|-------------|
| `arp.spoof on` | Start ARP spoofer. |
| `arp.ban on` | Start ARP spoofer in ban mode, meaning the target(s) connectivity will not work. |
| `arp.spoof/ban off` | Stop ARP spoofer. |


**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `arp.spoof.targets` | `<entire subnet>` | IP addresses to spoof ([a list of supported range formats](https://github.com/malfunkt/iprange)), this parameter also allows MAC addresses along with IP ranges. | 

**Examples**

Ban the address `192.168.1.6` from the network:

    > set arp.spoof.targets 192.168.1.6; arp.ban on

Spoof `192.168.1.2`, `192.168.1.3` and `192.168.1.4`:

    > set arp.spoof.targets 192.168.1.2-4; arp.spoof on