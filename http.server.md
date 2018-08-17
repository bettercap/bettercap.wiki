A simple HTTP server, used to serve files and scripts across the network.

**Commands**

| command | description |
|---------|-------------|
| `http.server on` | Start the HTTP server in the background. |
| `http.server off` | Stop the HTTP server in the background. |

**Parameters**

| parameter | default | description |
|-----------|---------|-------------|
| `http.server.path` | `.` | Server folder. | 
| `http.server.address` |  `<interface address>` | Address to bind the http server to. |
| `http.server.port` | `80` | Port to bind the http server to. |
| `http.server.certificate` |  | TLS certificate file, if not empty will configure this as a HTTPS server (will be auto generated if filled but not existing). |
| `http.server.key` |  | TLS key file, if not empty will configure this as a HTTPS server (will be auto generated if filled but not existing). |
| `http.server.certificate.bits` | `4096` | Number of bits of the RSA private key of the generated HTTPS certificate. |
| `http.server.certificate.commonname` | `bettercap` | Common Name field of the generated HTTPS certificate. |
| `http.server.certificate.country` | `US` | Country field of the generated HTTPS certificate. |
| `http.server.certificate.locality` | | Locality field of the generated HTTPS certificate. |
| `http.server.certificate.organization` | `bettercap devteam` | Organization field of the generated HTTPS certificate. |
| `http.server.certificate.organizationalunit` | `https://bettercap.org/` | Organizational Unit field of the generated HTTPS certificate. |

**Examples**

One liner to serve `/var/www/html`:

    $ sudo bettercap -eval "set http.server.path /var/www/html; http.server on"