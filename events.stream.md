This module is enabled by default and is responsible for reporting events (logs, new hosts being found, etc) during your interactive session.

**Commands**

| command | description |
|---------|-------------|
| `events.stream on` | Start the events stream. |
| `events.stream off` | Stop the events stream. |
| `events.show LIMIT?` | Show the events stream ( `LIMIT` is an optional parameter ). |
| `events.ignore FILTER` | Events with an identifier matching this filter will not be shown (use multiple times to add more filters). | 
| `events.include FILTER` | Used to remove filters passed with the events.ignore command. |
| `events.clear` | Clear the events stream buffer. |


**Examples**

Show every event:

    > events.show

Show the last 5 events, sleep one second and then clear the buffer:

    > events.show 5; sleep 1; events.clear

Ignore events from WiFi clients while using one of the [wifi modules](https://github.com/bettercap/bettercap/wiki/wifi):

    > events.ignore wifi.client. 

Start bettercap while muting events of the `net.recon` module ( new endpoint found, endpoint lost, etc ), sleep for one second and then enable them back (used to suppress initial discovery messages):

    $ sudo bettercap -eval "events.ignore endpoint.; sleep 1; events.include endpoint."