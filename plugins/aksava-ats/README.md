# Aksava ATS for Claude

[Aksava ATS](https://www.aksavagroup.com/ats) is a recruiting system from Aksava Group. A recruiting firm keeps its candidates, jobs, clients, placements and the conversations its team logs in one place.

This plugin connects Claude to Aksava ATS. It holds one address, the Aksava ATS MCP server, and nothing else. You sign in with OAuth. The plugin has no API key, no password and no secret.

## Before you start

You need an Aksava ATS account at a firm that uses Aksava ATS, and an administrator there must have approved you. There is no public sign-up. To ask about it for your firm, use the contact form on the [Aksava ATS page](https://www.aksavagroup.com/ats).

## What you can ask

- "Has anyone here spoken to this candidate in the last three months?"
- "Show me the live applications on this job and their stages."
- "Add a note to this client: they want to start interviews in February."
- "Move this application to the interview stage."

## Install

- **Claude Code:**

  ```
  claude plugin marketplace add aksava-ai/claude-plugins
  claude plugin install aksava-ats@aksava
  ```

  Then run `/mcp`, pick `aksava-ats`, and choose **Authenticate**.

- **Claude (web and desktop):** add **Aksava ATS** from the directory once its listing is live, then choose **Connect**.

If your Claude already has an Aksava ATS connector, do not add the plugin next to it: you would get every tool twice.

## Sign in

1. Your browser opens Aksava ATS. Sign in there if needed.
2. The page shows who is signed in and which organizations Claude can reach. Check the "Signed in as" line, then choose **Allow**. If you allowed it before, the button is **Continue**.
3. To disconnect, remove the connection in Claude.

## What the plugin contains, runs and sends

- `.mcp.json` names one remote MCP server: `https://ats.aksavagroup.com/api/mcp` (HTTP, OAuth 2.0). The plugin runs no code on your computer: it has no hooks, no scripts, no skills and no local server.
- The server lists its tools only after you sign in, and only the tools your account can use. Claude reads and changes records with the permissions you have, and each change is logged under your name.
- Claude sends its tool calls and their inputs to Aksava ATS only. These can hold personal data about candidates and clients, such as names, contact details, notes and what a CV says.
- When you report a problem or ask how to do something, Claude files a support ticket in Aksava ATS with a summary, also when it solved the question itself. You see your tickets on the Help page.

## If something does not work

- **No tools appear:** run `/mcp`, pick `aksava-ats`, and choose **Authenticate** again.
- **Every request is refused:** sign in to Aksava ATS in a browser once, and check that an administrator at your firm has approved your account.
- **Your role changed:** disconnect and connect again to get the tools of the new role.

## Support

Ask on the Help page inside Aksava ATS, or write to <support@aksavagroup.com>.

## License

The files in this plugin are under the MIT License (see `LICENSE`). The Aksava ATS service itself is not open source.
