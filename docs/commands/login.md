<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m login

Connect this machine to your workspace through a browser, with no token to copy.

It prints a link and a code, opens the link, and waits while you confirm the code on the page. Run in a Git repository, it makes that the workspace the repository uses. Where the repository's `.m3m.json` names a public workspace, it asks for that one. Run again for the same workspace, it saves a new token in the place of the old one, which you can then revoke. It never prints the token.

```text
m3m login [OPTIONS] [URL]
```

## Arguments

- `[URL]`: The control plane's URL, such as `https://cloud.m3m.example`. Without it, `m3m login` asks m3m Cloud's, `https://cloud.m3mlabs.com`

## Options

- `--json`: Render the result as JSON rather than text
- `--no-browser`: Print the link without opening a browser
