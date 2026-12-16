<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m init

Bind this clone to the workspace NAME, make a store a replica of the log of the token's workspace on the shared service at URL, or mark this folder.

`--workspace` creates the workspace's store where it is missing, and sets the clone's local `m3m.workspace`. With `--service`, the service creates the log of the workspace that `M3M_SERVICE_TOKEN` names, when it holds none. The replica is the store `M3M_STORE` or `M3M_WORKSPACE` names, or else this machine's workspace of the same name as the token's, and setup in a clone sets its local `m3m.workspace` to it. In a clone that reads that log at URL as the public log its `.m3m.json` names, the replica is that log's, taken as it stands, and setup binds nothing. It needs a service token: the environment's, else the one saved for URL, else the credentials file's. Once it succeeds, it saves the token for the workspace's log on URL in the service tokens file, and another token saved for them refuses setup. Where it takes the public log's replica, which it does only once the service answers a read of that log with no token, the token's line ends with the mark `public`, which setup adds to a line it finds without it. A replica sends the token saved for its log, else `M3M_SERVICE_TOKEN`, except a public log's, which sends only a token saved with the mark. It pulls before each read command, and sends its writes, land and discard included, to the service.

```text
m3m init [OPTIONS] <--workspace <NAME>|--service <URL>|--folder>
```

## Options

- `--json`: Render the result as JSON rather than text
- `--workspace <NAME>`: The workspace's name, such as `default`
- `--service <URL>`: The service's URL, such as `https://m3m.example.com`
- `--folder`: Mark this directory, in no Git checkout, as a folder's root: write `.m3m-folder` with a random identifier that names the folder, or print the identifier a marker here already holds. The marker covers every directory below it outside a checkout
