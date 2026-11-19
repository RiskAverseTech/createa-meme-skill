# Connecting the Create a Meme MCP

The skill drives the Create a Meme MCP tools (`createa_meme_*`).

**Installed as the Claude Code plugin?** Nothing to set up. The server ships
with the plugin, and Claude Code asks for your API key when you enable it and
keeps it in secure storage. If you added a `createa` server by hand before
installing the plugin, remove that entry so the tools don't appear twice.

**Using another client (Cursor, Cline, Continue, Claude Desktop)?** Follow the
setup guide at <https://docs.createa.meme/docs/mcp>.

## Get a free API key
Sign up at <https://dashboard.createa.meme>. Free tier = 20 credits/month (a
caption is 1 credit, an AI image 3). The key starts with `cam_live_`.

## Check it works
The `createa_meme_*` tools should be available after a restart. Ask: *"Make me a
meme about Monday standups."* If a tool reports a missing or invalid key,
re-enter it in the plugin's settings (or your client's MCP config).
