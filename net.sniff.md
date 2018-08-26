A network packet sniffer.

**Commands**

| command | description |
|---------|-------------|
| `net.sniff on` | Start the packet sniffer. |
| `net.sniff off` | Stop the packet sniffer. |
| `net.sniff stats` | Print the packet sniffer session configuration and statistics. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `net.sniff.output` |  | If set, the sniffer will write captured packets to this pcap file. |
| `net.sniff.source` | | If set, the sniffer will read from this pcap file instead of the current interface. |
| `net.sniff.verbose` | `false` | If true, every captured and parsed packet will be sent to the events.stream for displaying, otherwise only the ones parsed at the application layer (sni, http, etc). |
| `net.sniff.local` | `false` | If true it will consider packets from/to this computer, otherwise it will skip them. |
| `net.sniff.filter` | `not arp` | BPF filter for the sniffer. |
| `net.sniff.regexp` | | If set, only packets with a payload matching this regular expression will be considered. |

**Examples**

The [local-sniffer.cap](https://github.com/bettercap/caplets/blob/master/local-sniffer.cap) caplet will sniff, parse and print all packets on the local machine:

```sh
events.clear

set net.sniff.verbose false
set net.sniff.local true
# https://biot.com/capstats/bpf.html
# set net.sniff.filter not arp and not udp port 53

net.sniff on
```

In the [wpa_handshake.cap](https://github.com/bettercap/caplets/blob/master/wpa_handshake.cap) caplet instead, the sniffer is used to capture WPA2 handshakes while the user is deauthing clients:

```sh
...
# Sniff EAPOL frames ( WPA handshakes ) and save them to a pcap file.
set net.sniff.verbose true
set net.sniff.filter ether proto 0x888e
set net.sniff.output wpa.pcap
net.sniff on
...
```