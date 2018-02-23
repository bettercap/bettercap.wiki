Caplets, or `.cap` files are a powerful way to script bettercap's interactive sessions, think about them as the `.rc` files of Metasploit. You will find updated caplets and modules [in this repository](https://github.com/bettercap/caplets), you're strongly invited to check it out in order to fully understand the features of this tool.

Caplets are loaded with the `-caplet` argument, for example:

    $ sudo bettercap -caplet ./example.cap

Will load the `example.cap` file for the current folder. Additional parameters can be used [to configure caplets](https://github.com/bettercap/caplets/blob/master/http-req-dump.cap#L3), for instance, while the following command line with spoof and print HTTP request for the whole network:

    $ sudo bettercap -caplet path/to/caplets/http-req-dump.cap

This will only target a specific ip by overriding the `arp.spoof.targets` variable:

    $ sudo bettercap -caplet path/to/caplets/http-req-dump.cap -eval "set arp.spoof.targets 192.168.1.5"
