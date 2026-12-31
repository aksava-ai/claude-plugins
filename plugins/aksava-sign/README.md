# Aksava Sign for Claude

[Aksava Sign](https://sign.aksavagroup.com) is a free e-signature service from Aksava Group. You upload a PDF, place fields, and send it. The signers sign in the browser, and everyone gets a sealed PDF with a certificate of completion and a tamper-evident audit trail.

This plugin connects Claude to Aksava Sign. It holds the address of the Aksava Sign MCP server and one skill that tells Claude how to use it safely. You sign in with OAuth. The plugin has no API key, no password and no secret.

## What you can do

- See your documents, their status, who signed, and the audit trail.
- Start a draft from a template, or upload a PDF.
- Add signers and people who get a copy, and place signature, name and date fields.
- Send a document for signature, remind the signers, or cancel (void) a request.
- Get a one-time download of the original or the signed PDF.
- Report a problem to Aksava Sign support.

## Before you start

- You need an Aksava Sign account. During early access, sign-up is by invitation: ask for access at <https://sign.aksavagroup.com/request-access>.
- The free plan includes 100 sends each month.

## Install

- **Claude (web, desktop and mobile):** add **Aksava Sign** from the directory, then choose **Connect**.
- **Claude Code:**

  ```
  claude plugin marketplace add aksava-ai/claude-plugins
  claude plugin install aksava-sign@aksava
  ```

  Then run `/mcp`, pick `aksava-sign`, and choose **Authenticate**.

## Sign in

1. Your browser opens the Aksava Sign consent page. Sign in there if needed, with an email code or with Google.
2. The page shows what Claude may do. Choose **Allow**, or **Read only** to let Claude look but not change or send anything.
3. To disconnect, open Aksava Sign, **Settings**, **Connected apps**, and choose **Disconnect**. The tokens stop at once.

## What the plugin contains, runs and sends

- `.mcp.json` names one remote MCP server: `https://sign.aksavagroup.com/mcp` (HTTP, OAuth 2.0). The plugin runs no code on your computer: it has no hooks, no scripts and no local server.
- `skills/aksava-sign/SKILL.md` is text that tells Claude how to use the tools.
- Claude sends the tool calls and their inputs (document titles, recipient names and email addresses, field positions, the text of a problem report) to Aksava Sign only.
- To upload a PDF, Claude sends the file in one HTTP request to `https://sign.aksavagroup.com/api/v1/uploads`, with a one-time token from the `request_document_upload` tool. A download is one request to `https://sign.aksavagroup.com/api/v1/downloads`. The tokens go in a header, never in a link.
- Sending a document, a reminder or a cancellation emails real people in your name. The tools that change or send something are marked so, and Claude can ask you before it uses one.

## Tools

| Kind | Tools |
|---|---|
| Read only | `whoami`, `get_usage`, `list_envelopes`, `get_envelope`, `get_audit_trail`, `list_templates`, `get_template`, `get_download_link` |
| Add | `create_envelope_from_template`, `request_document_upload`, `place_default_fields`, `report_problem` |
| Change or send | `set_recipients`, `set_fields`, `delete_draft`, `send_envelope`, `remind`, `void_envelope` |

The operators of Aksava Sign also see admin tools for their own work. Other accounts never see them.

## Troubleshooting

- **You can't sign in.** Aksava Sign is invite-only for now. Ask for access at <https://sign.aksavagroup.com/request-access>, then sign in with the same email address.
- **Claude can look but not change or send anything.** The connection was made as read only. Disconnect it in Aksava Sign (**Settings**, **Connected apps**), connect again and choose **Allow** without **Read only**.
- **Claude asks you to connect again.** A connection ends when you disconnect it, or when it is not used for about 30 days. Connect again.
- **An upload is refused.** A PDF can be at most 10 MB and 100 pages. An upload address works once, for 15 minutes; a download address works once, for 5 minutes. Ask Claude for a new one.
- **There is no signed PDF yet.** The signed copy exists only after everyone has signed. Until then, only the original can be downloaded.
- **A send or a reminder is refused.** The free plan has 100 sends each month, up to 20 a day. A reminder can go out once an hour for each document.
- **A field is in the wrong place.** Open the draft in Aksava Sign and move it there before you send.
- **Something else.** Use the Help page at <https://sign.aksavagroup.com/help>, or write to support@aksavagroup.com.

## Privacy and support

- Privacy notice: <https://sign.aksavagroup.com/legal/privacy>
- Terms: <https://sign.aksavagroup.com/legal/terms>
- Developer page: <https://sign.aksavagroup.com/developers#mcp>
- Support: the Help page at <https://sign.aksavagroup.com/help>, or the contact address on the privacy notice. In Claude, you can also ask Claude to report a problem.

## License

The files in this plugin are under the MIT License (see `LICENSE`). The Aksava Sign service itself is not open source.
