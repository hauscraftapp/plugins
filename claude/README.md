# HausCraft for Claude

HausCraft builds houses in 3D from a conversation. Describe a house, a floor plan, a deck or a fence, and Claude lays out its walls, roof, doors and windows with HausCraft, sizes every board, and shows it in 3D.

This plugin connects Claude to HausCraft's remote MCP server, `https://hauscraft.app/mcp`. It runs no code on your machine.

## Install

```
/plugin install hauscraft --marketplace hauscraftapp/plugins
```

Calculators (rafters, trusses, stairs, decks, floor joists, fences, garden beds) and building from walls work without an account. To keep properties, sign in to HausCraft when Claude asks (in Claude Code, `/mcp`).

## What you can ask

- "Frame a 16 by 12 ft deck, 30 inches off the ground, against my house, and show me what to buy."
- "Make me a new property with a three-bedroom ranch house and show it in 3D."
- "Add a covered porch across the front of my house and show me how it looks now."
- "How much lumber does the cabin take?"

## What it sends

HausCraft sees only the tool calls Claude sends it and what's in them: the sizes, words and drawings Claude passes to a tool, and any picture or PDF of a floor plan you ask it to build from. It never sees the rest of your conversation.

Signed in, HausCraft keeps your account (email, name) and your properties: their buildings, lots, addresses and the files attached to them. Each tool call is logged (the tool, its arguments cut to 4,000 characters, the app's name) for three months, with your account and property only as one-way pseudonyms. HausCraft doesn't sell your data, show ads, or train AI models on your properties.

- Privacy policy: https://hauscraft.app/privacy/
- Terms: https://hauscraft.app/terms/
- Support: https://hauscraft.app/support/ (support@hauscraft.app)

HausCraft is not structural engineering: a span table, your local code or an engineer settles what each board has to be.
