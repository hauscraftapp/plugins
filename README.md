# HausCraft

HausCraft builds houses in 3D from a conversation: walls, roofs, rooms, decks and lots, every piece sized, with a materials takeoff. This repository packages its remote MCP server, `https://hauscraft.app/mcp` (streamable HTTP, OAuth 2.1 sign-in when your own properties are asked for), for AI app marketplaces.

- `claude/`: the Claude plugin, listed by `.claude-plugin/marketplace.json` (`/plugin install hauscraft --marketplace hauscraftapp/plugins`).
- `antigravity/`: the Google Antigravity plugin.
- `grok/`: the Grok Build plugin, listed by `.cursor-plugin/marketplace.json`.
- `openai/`: the ChatGPT and Codex plugin, zipped as `hauscraft-openai.zip` on each [release](https://github.com/hauscraftapp/plugins/releases).
- `gemini-extension.json`: the Gemini CLI extension (`gemini extensions install https://github.com/hauscraftapp/plugins`).
- `server.json`: its entry in the MCP Registry, `app.hauscraft/hauscraft`.

Calculators and building from walls work without an account. Signed in, HausCraft keeps your properties: change any part of a building by asking, build a house from a floor plan picture, count its materials, and see it in 3D.

- Website and docs: https://hauscraft.app/ai/
- Support: https://hauscraft.app/support/ (support@hauscraft.app)
- Privacy: https://hauscraft.app/privacy/
- Terms: https://hauscraft.app/terms/

HausCraft is not structural engineering: a span table, your local code or an engineer settles what each board has to be.

This repository is generated from HausCraft's own source and replaced whole each time it is published: a change made here is lost. To report a problem or ask for a change, write to support@hauscraft.app.
