# Accessing the LMU REST API

The LMU REST API is exposed by the game’s built‑in **WebUI**.  The settings that control how the API is reachable live in the game’s configuration file:

```
UserData/player/Settings.JSON
```

## Default configuration

When the game starts with its stock configuration the following values are used:

| Setting          | Default value | Meaning
|------------------|---------------|--------
| **WebUI bind**   | `127.0.0.1`   | Bind address – only reachable from the same machine.
| **WebUI port**   | `6397`        | TCP port used by the WebUI.

With these defaults the WebUI is available at:

```
http://localhost:6397
```

Append the endpoint path exactly as declared in the Swagger specification.
For example, `GET /navigation/state` is available at:

```
http://localhost:6397/navigation/state
```

Do not prepend `/rest` to endpoint paths; some paths already include it.

You can also browse the full Swagger UI at:

```
http://localhost:6397/swagger/index.html
```

## Exposing the API externally

If you need the API to be reachable from other machines (for example, when
running a headless server or accessing it from a remote client) you can edit
`Settings.JSON`:

```json
{
  "Miscellaneous": {
    "WebUI bind": "127.0.0.1",   // or a specific IP address
    "WebUI port": 6397
  }
}
```

* `0.0.0.0` binds to all interfaces – useful for public or LAN access.
* An explicit IP address (e.g. `192.168.1.100`) restricts access to that
  interface only.

After restarting LMU the API will be reachable at the configured host and
port.  The Swagger UI URL will update accordingly.

* **Firewall** – If you expose the API on a network, make sure the port
  (default `6397`) is open in your firewall so that external clients can
  connect.

> **Note** – Changing the bind address or port does **not** affect any
> existing client connections.  Clients will need to reconnect to the new
> address.

## Quick reference

| Host | Port | WebUI Base URL | Swagger URL |
|------|------|----------------|-------------|
| `localhost` | `6397` | `http://localhost:6397` | `http://localhost:6397/swagger/index.html` |
| `<your‑IP>` | `<config‑port>` | `http://<your‑IP>:<config‑port>` | `http://<your‑IP>:<config‑port>/swagger/index.html` |

The information above is based on the **LMU game version** used in this
documentation.  If you are running a different patch, consult the
`Settings.JSON` file that ships with your version.
