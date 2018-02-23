Replies to DNS messages with spoofed responses.

**Commands**

| command | description |
|---------|-------------|
| `dns.spoof on` | Start the DNS spoofer in the background. |
| `dns.spoof off` | Stop the DNS spoofer in the background. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `dns.spoof.domains` | `*` | Comma separated values of domain names to spoof or `*` for all. | 
| `dns.spoof.address` |  `<interface address>` | IP address to map the domains to. |
| `dns.spoof.all` | `false` | If true the module will reply to every DNS request, otherwise it will only reply to the one targeting the local pc. |

**Examples**

Every DNS request coming to this computer for the `example.com` domain will resolve to the address `1.2.3.4`:

    > set dns.spoof.domains example.com; set dns.spoof.address 1.2.3.4; dns.spoof on