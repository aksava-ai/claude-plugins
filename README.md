# Aksava Group plugins for Claude

This repository is the Claude plugin marketplace `aksava` from Aksava Group. It holds two plugins, one folder each:

| Plugin | What it does |
|---|---|
| [`aksava-sign`](plugins/aksava-sign/README.md) | Send PDFs for e-signature with [Aksava Sign](https://sign.aksavagroup.com) from Claude. |
| [`aksava-ats`](plugins/aksava-ats/README.md) | Work in [Aksava ATS](https://www.aksavagroup.com/ats), a recruiting system, from Claude. For firms that already use it. |

## Use it in Claude Code

```
claude plugin marketplace add aksava-ai/claude-plugins
claude plugin install aksava-sign@aksava
claude plugin install aksava-ats@aksava
```

Install only the one you need. Then run `/mcp`, pick `aksava-sign` or `aksava-ats`, and choose **Authenticate**.

## Use it in Claude (web and desktop)

Add the plugin from the Claude directory once its listing is live. Before that, you can upload it as a zip: make it with `cd plugins && zip -r ../aksava-sign.zip aksava-sign -x '*.DS_Store'` (or `aksava-ats`), then open **Customize**, **Plugins**, **Add**, **Upload plugin**.

## Check the files

```
claude plugin validate plugins/aksava-sign --profile directory
claude plugin validate plugins/aksava-ats --profile directory
claude plugin validate .
```

## Release a new version

Raise `version` in the plugin's own `.claude-plugin/plugin.json` in the same commit as the change, then push to `main`. The Claude directory follows `main`.

## License

MIT, for the files in this repository. The Aksava Sign and Aksava ATS services are not open source.
