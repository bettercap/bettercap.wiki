### error while loading shared libraries: libpcap.so.1

If you already have libpcap installed, for istance:

    /usr/lib/i386-linux-gnu/libpcap.so.0.8
    /usr/lib/i386-linux-gnu/libpcap.so.1.8.1
    /usr/lib/x86_64-linux-gnu/libpcap.so.0.8
    /usr/lib/x86_64-linux-gnu/libpcap.so.1.8.1

this error is due to bettercap being compiled on a GNU/Linux distribution with a different naming convention of this library, in this case all you have to do is creating a symlink to the version bettercap expects (or directly compile from source on your target system in order to link against the correct library).