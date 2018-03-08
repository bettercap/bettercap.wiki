Make sure you have a correctly configured **Go >= 1.8** environment, that `$GOPATH/bin` is in `$PATH` and the `libpcap-dev` package installed for your system, otherwise you can compile it from sources with:

    $ wget https://www.tcpdump.org/release/libpcap-1.8.1.tar.gz
    $ tar xvf libpcap-1.8.1.tar.gz && cd libpcap-1.8.1
    $ ./configure --prefix=/usr --disable-optimizer-dbg --disable-yydebug --disable-bluetooth --disable-dbus --without-libnl --without-dag --without-septel --without-snf --without-turbocap
    $ make -j4
    $ sudo make install

Then you can just:

    $ go get github.com/bettercap/bettercap

This command will download bettercap, install its dependencies, compile it and move the `bettercap` executable to `$GOPATH/bin`.

Now you can use `sudo bettercap -h` to show the basic command line options and just `sudo bettercap` to start an interactive session on your default network interface.