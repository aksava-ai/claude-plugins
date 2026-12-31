# Aksava Sign for Claude

Aksava Sign is a free e-signature service from Aksava Group. You upload a PDF, place fields, and send it. The signers sign in the browser, and everyone gets a sealed PDF with a certificate of completion and a tamper-evident audit trail.

This plugin connects Claude to Aksava Sign. It holds the address of the Aksava Sign MCP server and one skill that tells Claude how to use it safely. You sign in with OAuth. The plugin has no API key, no password and no secret.

## What you can do

- See your documents, their status, who signed, and the audit trail.
- Start a draft from a template, or upload a PDF.
- Add signers and people who get a copy, and place signature, name and date fields.
- Send a document for signature, remind the signers, or cancel (void) a request.
- Get a one-time download of the original or the signed PDF.
- Report a problem to Aksava Sign support.

## Before you start

- You need an Aksava Sign account. During early access, sign-up is by invitation: ask for access on the Aksava Sign website.
- The free plan includes 100 sends each month.

## Connect

Add Aksava Sign from the Claude directory, then choose Connect. In Claude Code, open the list of MCP servers, pick Aksava Sign and choose Authenticate.

## Sign in

1. Your browser opens the Aksava Sign consent page. Sign in there if needed, with an email code or with Google.
2. The page shows what Claude may do. Choose **Allow**, or **Read only** to let Claude look but not change or send anything.
3. To disconnect, open Aksava Sign, **Settings**, **Connected apps**, and choose **Disconnect**. The tokens stop at once.

## What the plugin contains, runs and sends

- The plugin names one remote MCP server, run by Aksava Group for Aksava Sign (HTTPS, OAuth 2.0). Its address is in the plugin's MCP settings file. The plugin runs no code on your computer: it has no hooks, no scripts and no local server.
- One skill, a text file, tells Claude how to use the tools.
- Claude sends the tool calls and their inputs (document titles, recipient names and email addresses, field positions, the text of a problem report) to Aksava Sign only.
- To upload or download a PDF, Claude makes one separate HTTPS request to the same Aksava Sign server, with a one-time token. The token goes in a header, never in a link.
- Sending a document, a reminder or a cancellation emails real people in your name. The tools that change or send something are marked so, and Claude can ask you before it uses one.

## Tools

- **Read only (8):** your account, your monthly use, the list of documents, one document, its audit trail, the list of templates, one template, and a one-time download.
- **Add (4):** a draft from a template, a one-time PDF upload, default fields on a draft, and a problem report.
- **Change or send (6):** set the recipients, set the fields, delete a draft, send a document, send a reminder, and cancel a request.

The operators of Aksava Sign also see admin tools for their own work. Other accounts never see them.

## Troubleshooting

- **You can't sign in.** Aksava Sign is invite-only for now. Ask for access on the Aksava Sign website, then sign in with the same email address.
- **Claude can look but not change or send anything.** The connection was made as read only. Disconnect it in Aksava Sign (**Settings**, **Connected apps**), connect again and choose **Allow** without **Read only**.
- **Claude asks you to connect again.** A connection ends when you disconnect it, or when it is not used for about 30 days. Connect again.
- **An upload is refused.** A PDF can be at most 10 MB and 100 pages. An upload works once, for 15 minutes; a download works once, for 5 minutes. Ask Claude for a new one.
- **There is no signed PDF yet.** The signed copy exists only after everyone has signed. Until then, only the original can be downloaded.
- **A send or a reminder is refused.** The free plan has 100 sends each month, up to 20 a day. A reminder can go out once an hour for each document.
- **A field is in the wrong place.** Open the draft in Aksava Sign and move it there before you send.
- **Something else.** Use the Help page in Aksava Sign, or write to support@aksavagroup.com.

## Privacy and support

- The privacy notice and the terms are linked at the bottom of the public pages of the Aksava Sign website. The plugin's manifest also has the address of the privacy notice.
- For support, use the Help page in Aksava Sign or write to support@aksavagroup.com. In Claude, you can also ask Claude to report a problem.

## License

The files in this plugin are under the MIT License, in the LICENSE file. The Aksava Sign service itself is not open source.
