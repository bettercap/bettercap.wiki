This module is enabled by default and is responsible for reporting events (logs, new hosts being found, etc) during your interactive session.

**Commands**

| command | description |
|---------|-------------|
| `events.stream on` | Start the events stream. |
| `events.stream off` | Stop the events stream. |
| `events.show LIMIT?` | Show the events stream ( `LIMIT` is an optional parameter ). |
| `events.clear` | Clear the events stream buffer. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `events.stream.filter` | | If filled, filter events by this prefix type. | 

**Examples**

Show every event:

    > events.show

Show the last 5 events, sleep one second and then clear the buffer:

    > events.show 5; sleep 1; events.clear