On [some Go versions](https://github.com/golang/go/issues/23739) there is a bug which causes [the compilation to fail](https://github.com/bettercap/bettercap/issues/101) with the following message:

> go build github.com/bettercap/gopacket/pcap: invalid flag in #cgo LDFLAGS: /usr/lib/x86_64-linux-gnu/libpcap.a

In such case it is advised to change to another Go version before building as described on #101 or use this command line:

    $ export CGO_LDFLAGS_ALLOW=".*\.a"
    $ go get github.com/bettercap/bettercap