<!-- `just docs-commands` writes this page from the help of `m3m`. Change the help, not the page. -->

# m3m login

Connect this machine to your workspace's log on a shared service through a browser, with no token to copy.

It asks the control plane at URL, or m3m Cloud's without one, to start an exchange, with this machine's host name as the name of its token. In a checkout whose `.m3m.json` names a public log, the exchange asks for a token for that log. It prints the exchange's link and code on standard error, opens the link in a browser, and waits while you confirm the code on the control plane's site. Then it saves the token the control plane gives, and sets up a replica of the log it names on the service it names, as `M3M_SERVICE_TOKEN=<token> m3m init --service <url>` does. Run again where the store is a replica of that log already, it saves the new token in the place of the old one, which you can then revoke. It never prints the token. A refusal prints the control plane's message, and a server that runs no exchange, such as `m3m-server`, is refused, naming the join line that m3m Cloud's Tokens page shows.

```text
m3m login [OPTIONS] [URL]
```

## Arguments

- `[URL]`: The control plane's URL, such as `https://cloud.m3m.example`. Without it, `m3m login` asks m3m Cloud's, `https://cloud.m3mlabs.com`

## Options

- `--json`: Render the result as JSON rather than text
- `--no-browser`: Print the link without opening a browser
