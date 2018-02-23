This module can be used to execute a given set of commands periodically in the interactive session. 

**Commands**

| command | description |
|---------|-------------|
| `ticker on` | Start the ticker. |
| `ticker off` | Stop the ticker. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `ticker.commands` | `clear; net.show` | List of commands separated by a `;`. | 
| `ticker.period` | `1` | Ticker period in seconds. |

**Examples**

Start probing for hosts, clear the screen and plot discovered endpoints every second (will use default parameters):

    > net.probe on; clear; ticker on