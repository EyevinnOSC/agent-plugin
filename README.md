# Liivo Cloud plugin for Claude Code

Host your own apps, databases and open source services on [Liivo Cloud](https://www.liivo.ai/) from your Claude Code
session. Liivo Cloud was previously called Open Source Cloud (OSC), and the tool names still start with `osc`.

The plugin connects Claude Code to the Liivo Cloud MCP server at `https://my.liivo.ai/mcp`:

- `osc_search_tools`: finds the right tool for a task
- `osc_call_tool`: read-only calls, such as describing an instance, checking status or reading logs
- `osc_write_tool`: calls that create, change or delete something in your workspace
- `upload-object-to-bucket-from-url`: copies a file from a web address to a storage bucket in your workspace
- `ask-osc-architect`: answers questions about architecture and which services to choose. Another company's AI model
  writes these answers, see [AI models](#ai-models)

Three guided skills are included:

- **Deploy My Repo**: puts a git repository live as a private app and gives you its URL
- **Live Streaming**: takes RTMP from OBS and serves HLS to viewers, with `eyevinn-live-encoding`
- **Open Intercom**: a browser-based crew intercom, with `eyevinn-intercom-manager`, a WebRTC SFU and CouchDB

## Install

In Claude Code:

```
/plugin marketplace add EyevinnOSC/agent-plugin
/plugin install liivo-cloud@agent-plugin
```

Then run `/mcp`, select `liivo-cloud` and sign in. Signing in creates your Liivo account if you do not have one.
Before your first app goes live, we ask you to add a card. Adding it costs nothing.

**If you installed the plugin under its earlier name, `osc`:** update the marketplace with
`/plugin marketplace update agent-plugin`. The plugin then moves to the new name. If it does not show up, run
`/plugin install liivo-cloud@agent-plugin` and then `/reload-plugins`. The server address has changed, so you need to
sign in once more.

## Use the skills

Ask in chat:

- "Deploy this repo on Liivo" starts `deploy-my-repo`
- "Set up the live streaming stack" starts `live-streaming`
- "Set up Open Intercom" starts `open-intercom`

You can also ask for something directly, for example "Create a PostgreSQL database on Liivo Cloud".

## What the plugin can change

`osc_write_tool` can create, change and permanently delete apps, databases and other resources in your Liivo Cloud
workspace, and `upload-object-to-bucket-from-url` writes files to your storage. Running resources spend tokens from your plan. Claude Code asks for your permission before a tool runs,
unless you have allowed the tool in your settings.

## AI models

Answers from `ask-osc-architect` are written by an AI model run by **Mistral AI**, not by Claude. If a request to
Mistral AI fails, the same request goes to **OpenAI**, and its model writes the answer. The request holds the question,
the list of published services and excerpts from our documentation. Both companies keep requests and answers for up to
30 days to monitor abuse, and neither uses them to train models.

The full list of companies that process data for us is at
[www.liivo.ai/subprocessors.html](https://www.liivo.ai/subprocessors.html).

## Troubleshooting

**The sign-in does not appear or complete.** Run `/mcp`, select `liivo-cloud` and choose to authenticate again. The
sign-in opens in your browser at app.osaas.io, which is our sign-in address. If the browser does not open, copy the URL
that Claude Code prints and open it yourself.

**Tools are missing after install.** Run `/reload-plugins`, or restart Claude Code, and check that `liivo-cloud` shows
as connected in `/mcp`.

## Support and terms

- Documentation: [www.liivo.ai/connect.html](https://www.liivo.ai/connect.html)
- Support: [help@liivo.ai](mailto:help@liivo.ai)
- Privacy: [www.liivo.ai/privacy.html](https://www.liivo.ai/privacy.html)

## License

MIT
