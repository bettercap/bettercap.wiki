A TCP transparent proxy that can be scripted using [javascript modules](https://github.com/bettercap/bettercap/wiki/tcp.modules). If used together with a spoofer, all TCP traffic to a given address and port will be redirected to it and it will automatically handle port redirections as needed.


**Commands**

| command | description |
|---------|-------------|
| `tcp.proxy on` | Start the TCP proxy. |
| `tcp.proxy off` | Stop the TCP proxy. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `tcp.port` | `443` | TCP port to redirect when the proxy is activated. |
| `tcp.address` |  | **Mandatory** remote address of the TCP proxy. |
| `tcp.proxy.port` | `8443` | Port to bind the TCP proxy to. |
| `tcp.proxy.address` | `<interface address>` | Address to bind the TCP proxy to. |
| `tcp.proxy.script` | | Path of a [proxy module script](https://github.com/bettercap/bettercap/wiki/tcp.modules). |