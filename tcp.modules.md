The `tcp.proxy` module can be scripted using javascript files that must declare at least one of the following functions:

```js
// called when the script is loaded
function onLoad() {

}

// called when data is available
// return an array of bytes to override "data"
function onData(from, to, data) {

}
```

Modules can change the `data` buffer and return it, signaling the module to override the original buffer. For instance the [tcp-req-dump.cap caplet](https://github.com/bettercap/caplets/blob/master/tcp-req-dump.cap) is using the `onData` function in order to override requests to `example.com` on port `80`:

```js
function onData(from, to, data) {
    if( data.indexOf("Accept-Encoding: gzip, deflate") != -1 ) {
        log("Disabling gzip response");
        data = data.replace("Accept-Encoding: gzip, deflate", "Accept-Encoding: text/plain");
        return data;
    }

    return data.replace(/Example/g, "POPOPOP");
}
```
### Builtin Functions

Modules can use the following builtin functions.

| function | description |
|----------|-------------|
| `readFile("/path/to/file")` | Return the contents of a file as a string. |
| `log("message")` | Log a message in the interactive session (its level will be `INFO`). |
| `env("iface.ipv4")` | Read a variable. |
| `env("foo", "bar")` | Set a variable. |