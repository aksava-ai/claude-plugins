# Aksava Group plugins for Claude

This repository is the Claude plugin marketplace `aksava` from Aksava Group. It holds one plugin:

| Plugin | What it does |
|---|---|
| [`aksava-sign`](plugins/aksava-sign/README.md) | Send PDFs for e-signature with [Aksava Sign](https://sign.aksavagroup.com) from Claude. |

## Use it in Claude Code

```
claude plugin marketplace add aksava-ai/claude-plugins
claude plugin install aksava-sign@aksava
```

Then run `/mcp`, pick `aksava-sign`, and choose **Authenticate**.

## Use it in Claude (web and desktop)

Add **Aksava Sign** from the Claude directory. Before the listing is live, you can upload the plugin as a zip: make it with `cd plugins && zip -r ../aksava-sign.zip aksava-sign -x '*.DS_Store'`, then open **Customize**, **Plugins**, **Add**, **Upload plugin**.

## Check the files

```
claude plugin validate plugins/aksava-sign --profile directory
claude plugin validate .
```

## Release a new version

Raise `version` in `plugins/aksava-sign/.claude-plugin/plugin.json` in the same commit as the change, then push to `main`. The Claude directory follows `main`.

## License

MIT, for the files in this repository. The Aksava Sign service is not open source.
