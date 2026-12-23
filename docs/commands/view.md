<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m view

Write one page that shows the workspace's mems, and open it in a browser.

The page holds every live mem this checkout sees, those on other repositories' files included. It draws them as lines across a ring of the sources, folders and files they stand on. Choose one of those to see its mems, or several to see only the mems that run between them. The page also finds a mem by the words of its reason or a file's name, and shows its reason and its history beside the passages it ties together. In a workspace that has joined a service, each run asks the service for that history.

It marks the mems that `m3m drift --all` reports here, with what changed under each. A strip counts, for each day, the mems that were proposed, confirmed and retired, and those that were updated or confirmed after their content had changed. Choose a day to see the mems as they stood by its end. The page shows all this as this run read it, and a later run writes it again.

It is one HTML file that loads and sends nothing, and only you can read it. `m3m` writes it in the workspace's own directory, prints its path, and opens it where this machine has a display. With `--json`, it opens nothing.

```text
m3m view [OPTIONS]
```

## Options

- `--json`: Render the result as JSON rather than text
- `--output <FILE>`: Write the page to this file instead. A browser installed as a snap, as Ubuntu's Firefox is, cannot read a hidden directory, where the workspace's own is by default
